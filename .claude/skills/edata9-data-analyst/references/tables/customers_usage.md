# 고객 · 사용 테이블

고객(`customers`)과 월별 사용량(`usage_monthly`). 월말 유지 고객, 활성 고객, 월 청구 합계, 신규 가입이 이 두 표에서 나온다.

## 기본 정보

**«고객»은 `customers` 한 줄**이다. 방문자(`visitor_id`)와 다르다. 방문자가 이어진 고객은 6,485명뿐이다.

## 표준 거르기

테스트 · 내부 플래그가 없다. 월 단위 지표는 월말 유지 조건을 건다.
```sql
WHERE signup_date <= DATE '{month_end}'
  AND (churn_date IS NULL OR churn_date > DATE '{month_end}')
```

---

## customers
**위치**: `data/customers.parquet`
**한 줄**: 고객 1명 · 50,000행
**기본 키**: `customer_id` (중복 없음)

| 컬럼 | 타입 | 설명 | 주의 |
|---|---|---|---|
| **customer_id** | VARCHAR | 고객 ID (`C000001`~`C050000`) | |
| customer_name | VARCHAR | 고객 이름 | 개인 정보 |
| visitor_id | VARCHAR | 가입 전 방문자 ID | **43,515명이 비어 있음** |
| **signup_date** | DATE | 가입일 | 2018-12-25 ~ 2025-12-31 |
| acquisition_channel | VARCHAR | 유입 채널 | 값: 오프라인 · 검색 · 디스플레이 · 추천 · 제휴 |
| campaign_id | VARCHAR | 유입 캠페인 | 43,515명이 비어 있음 |
| plan_type | VARCHAR | 요금제 | 값: 알뜰 · LTE기본 · LTE무제한 · 5G프리미엄 · 5G스탠다드 |
| monthly_fee | INTEGER | 월 요금 | |
| age_group | VARCHAR | 연령대 | |
| region | VARCHAR | 지역 | |
| device_os | VARCHAR | 단말 OS | |
| is_churned | BOOLEAN | 해지 여부 | **지금 시점** 상태. 지난 달 계산에 쓰지 않는다 |
| **churn_date** | DATE | 해지일 | 해지하지 않았으면 NULL |

`churn_date` 가 비어 있는 행은 42,744명이고, `is_churned = FALSE` 인 행도 42,744명이다. 두 컬럼은 서로 어긋나는 행이 없다(확인한 시점 기준).

**관계**: `usage_monthly` · `support_tickets` · `csat_survey` · `voc` 가 `customer_id` 로 이 표를 가리킨다. `campaigns` 는 `campaign_id`, `sessions` 는 `visitor_id` 로 이어진다.

---

## usage_monthly
**위치**: `data/usage_monthly.parquet`
**한 줄**: 고객 × 월 · 523,825행
**기본 키**: (`customer_id`, `year_month`) — 중복 없음
**기간**: 2025-01 ~ 2025-12

| 컬럼 | 타입 | 설명 | 주의 |
|---|---|---|---|
| **customer_id** | VARCHAR | 고객 ID | |
| **year_month** | VARCHAR | 월 (`YYYY-MM`) | **문자열**. 날짜 계산엔 변환 |
| data_gb | DOUBLE | 데이터 사용량(GB) | 평균 17.27, 중앙값 14.36. 오른쪽으로 긴 꼬리 → 중앙값이 «보통 고객»에 가깝다 |
| voice_min | BIGINT | 통화(분) | |
| sms_count | BIGINT | 문자 건수 | 0인 행 5개 |
| **billing_amount** | INTEGER | 청구액(원) | 평균 33,417 |
| **app_login_count** | INTEGER | 앱 로그인 횟수 | 0인 행 131개 |
| service_count | BIGINT | 부가서비스 수 | 0인 행이 9.05% |
| is_active | BOOLEAN | 활성 여부 | **523,825행 전부 true — 쓸 수 없다** |

**관계**: `customer_id` → `customers.customer_id` (고아 0). 사용 기록이 있는 고객은 49,985명이고 15명은 기록이 없다.

**행 수 추이**: 2025-01 43,845행 → 2025-12 43,412행으로 매달 줄어든다. 해지 고객이 빠지는 구조일 가능성이 있으나 확인하지 않았다(카드의 추정).

---

## 자주 쓰는 쿼리

### 월별 가입 고객 수
```sql
SELECT strftime(signup_date, '%Y-%m') AS month, COUNT(*) AS new_customers
FROM customers
WHERE signup_date BETWEEN DATE '2025-01-01' AND DATE '2025-12-31'
GROUP BY 1
ORDER BY 1
```

### 월별 월말 유지 고객 수와 청구 합계
```sql
SELECT u.year_month,
       COUNT(*) AS retained_with_usage,
       SUM(u.billing_amount) AS billing_total
FROM usage_monthly u
JOIN customers c ON c.customer_id = u.customer_id
WHERE c.signup_date <= last_day(CAST(u.year_month || '-01' AS DATE))
  AND (c.churn_date IS NULL OR c.churn_date > last_day(CAST(u.year_month || '-01' AS DATE)))
GROUP BY u.year_month
ORDER BY u.year_month
```
`retained_with_usage` 는 «월말 유지이면서 그 달 사용 기록이 있는 고객»이다. 2025-01(43,297)과 2025-12(42,744)는 월말 유지 고객 수(정의서)와 같았지만, 나머지 달은 대조하지 않았다. 월말 유지 고객 수는 항상 `customers` 만으로 센다.

---

## 자주 하는 실수

1. **`is_churned` 로 지난 달을 센다** — `signup_date` · `churn_date` 로 센다.
2. **`is_active` 로 활성 고객을 센다** — 전부 true. 정의서(로그인 8회 이상)를 쓴다.
3. **`year_month` 를 날짜처럼 비교한다** — `'2025-12'` 문자열로 비교하거나 변환한다.
4. **사용 기록이 없는 15명을 놓친다** — `customers` 기준 지표와 `usage_monthly` 기준 지표의 고객 수가 다를 수 있다.
