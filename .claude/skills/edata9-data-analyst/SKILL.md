---
name: edata9-data-analyst
description: "edata9 통신사(가상 데이터) 분석 스킬. data/ 의 parquet 12개를 edata9-data 로 조회할 때 쓰는 고객 · 지표 · 테이블 맥락을 담고 있다. 활성 고객, 월말 유지 고객, 월 청구 합계, 고객당 매출, 신규 가입, 상담 만족도(csat), 이탈 · 해지, 상담 문의, 앱 로그인, 사용량, 캠페인 · 퍼널 · 실험 데이터를 묻거나 SQL 을 짤 때 반드시 먼저 읽는다. 고객 · 사용자 · 방문자가 섞여 나오는 질문, 해지일 · is_churned 를 쓰는 질문, 테이블을 조인하는 질문에서 특히 쓴다."
---

# edata9 데이터 분석

> 이 스킬은 `/data-context-extractor` 로 만든 **예시 초안**이다. 질문 5개에 대한 답은 사용자가 정한 것이 아니라 `metrics/` 정의서 · 데이터 조회 결과 · `data/usage_monthly_카드.md` 에서 가져와 채웠다. 실제로 쓰기 전에 분석가가 읽고 고쳐야 한다.

## SQL 방언: DuckDB (parquet)

- `data/*.parquet` 12개를 `edata9-data` MCP 로 조회한다. **읽기 전용**이고 `SELECT` · `WITH` 로 시작하는 문장 한 개만 돈다.
- 날짜 리터럴은 `DATE '2025-12-31'`. 이 대화에서 `BETWEEN`, `last_day()`, `string_agg(DISTINCT …)` 가 돌아가는 것을 확인했다.
- `usage_monthly.year_month` 는 날짜가 아니라 `'YYYY-MM'` **문자열**이다. 날짜 계산이 필요하면 변환한다.
- 결과는 «전체 행 수 + 앞 20행»만 돌아온다. 큰 결과는 집계해서 가져온다.
- 테이블은 SQL 에 나올 때 그 테이블만 읽는다.

---

## 지표를 세 달라는 말을 받으면 (가장 먼저)

1. `metrics/` 의 정의서를 찾아 읽고, **그 정의대로** 센다. 정의서에 sql 이 있으면 그 SQL 에 기준월을 넣어 쓴다.
2. 답의 첫 줄에 어느 정의서(id)를 따랐는지 적는다.
3. 정의서가 없는 지표면 세지 말고, 정해야 할 암묵적 가정을 먼저 묻는다.

정의서 목록은 `references/metrics.md`.

---

## 엔터티 구분

**«고객»은 이것이다.**
- **고객**: 가입한 사람 한 명 (`customers.customer_id`, 예 `C000001`). 지표의 «고객»은 모두 이것이다.
- **방문자**: 웹 방문자 한 명 (`visitor_id`). 가입 전 사람을 포함한다. `sessions` · `funnel_events` · `experiment_assignments` 가 이 키를 쓴다.
- **상담원**: 문의를 처리하는 직원 (`agents.agent_id`). 고객이 아니다.

**고객과 방문자는 대부분 이어지지 않는다.** `customers.visitor_id` 는 50,000명 중 **43,515명이 비어 있다**(`campaign_id` 도 같은 43,515명이 비어 있다). 방문자가 이어진 고객은 6,485명이고, 그 `visitor_id` 는 모두 `sessions` 에 있다. 퍼널 · 실험 데이터로 고객 전체를 설명하지 않는다.

**단위를 섞지 않는다.** 상담 만족도는 고객 수가 아니라 **문의 건수**다. 한 고객이 문의 · 설문을 여러 번 할 수 있다.

관계와 키는 `references/entities.md`.

---

## 용어

| 용어 | 정의 | 주의 |
|---|---|---|
| 월말 유지 고객 | 가입일 ≤ 말일, 해지일이 없거나 말일보다 뒤인 고객 | `is_churned` 로 세지 않는다 |
| 활성 고객 | 그 달 앱 로그인 8회 이상 (월말 유지 고객 중) | `usage_monthly.is_active` 는 쓸 수 없다 |
| 만족 | 설문 `csat` 4점 이상 | 5점만이 아니다 |
| 설문 응답 문의 | `csat_survey` 에 행이 있는 문의 | 문의의 일부(32,789건 중 9,687건)만 응답한다 |
| 퇴사한 상담원 | `agents.is_resigned = TRUE` | 상담 만족도에서는 이들의 문의를 뺀다 |

---

## 표준 거르기

`is_test` · `is_internal` 같은 테스트 · 내부 플래그 컬럼은 이 데이터에 **없다**. 항상 거는 조건은 지표마다 정의서의 «제외»에 있다.

```sql
-- 월말 유지 고객 (월말 기준 가입 상태)
WHERE signup_date <= DATE '{month_end}'
  AND (churn_date IS NULL OR churn_date > DATE '{month_end}')

-- 상담 만족도: 퇴사한 상담원의 문의 제외
JOIN agents a ON a.agent_id = t.agent_id
WHERE a.is_resigned = FALSE
```

**덮어쓸 때:** 정의서와 다른 기준으로 보고 싶다고 사용자가 말하면 그 기준을 먼저 확인하고, 정의서의 «버린 정의»에 이미 있는지 본다.

---

## 핵심 지표

여섯 정의서의 요약이 `references/metrics.md` 에 있다. 값은 항상 정의서 SQL 로 센다.

| 지표 | 정의서 id | 단위 |
|---|---|---|
| 신규 가입 고객 수 | `new_customers` | 명 |
| 월말 유지 고객 수 | `month_end_retained_customers` | 명 |
| 활성 고객 비율 | `active_customer_ratio` | % |
| 월 청구 합계 | `monthly_billing_total` | 원 |
| 고객당 매출 | `revenue_per_customer` | 원 |
| 상담 만족도 | `csat_satisfaction_rate` | % |

---

## 데이터 범위

| 테이블 | 기간 |
|---|---|
| `usage_monthly` | 2025-01 ~ 2025-12 (12개월) |
| `support_tickets` | 접수일 2025-01-01 ~ 2025-12-31 |
| `csat_survey` | 설문일 2025-01-02 ~ **2026-01-03** |
| `customers` | 가입일 2018-12-25 ~ 2025-12-31 |

설문은 문의가 접수된 달 다음에도 들어온다. **월 귀속은 설문일이 아니라 문의 접수일(`created_date`)** 로 한다.

갱신 주기는 확인하지 못했다. 이 데이터는 가상(합성) 데이터다.

---

## 참고 파일

| 영역 | 파일 | 용도 |
|---|---|---|
| 엔터티 | `references/entities.md` | 키 · 관계 · 조인 확인 결과 |
| 지표 | `references/metrics.md` | 정의서 여섯 장의 요약 |
| 고객 · 사용 | `references/tables/customers_usage.md` | `customers`, `usage_monthly` |
| 상담 | `references/tables/support.md` | `support_tickets`, `csat_survey`, `agents`, `voc` |
| 마케팅 · 퍼널 | `references/tables/marketing.md` | `campaigns`, `ad_spend`, `sessions`, `funnel_events`, `experiments`, `experiment_assignments` |

---

## 자주 쓰는 쿼리

### 월말 유지 고객 수 (2025-12)
```sql
SELECT COUNT(*) AS numerator
FROM customers
WHERE signup_date <= DATE '2025-12-31'
  AND (churn_date IS NULL OR churn_date > DATE '2025-12-31')
```

### 월 청구 합계 (2025-12)
```sql
SELECT SUM(u.billing_amount) AS numerator
FROM usage_monthly u
JOIN customers c ON c.customer_id = u.customer_id
WHERE u.year_month = '2025-12'
  AND c.signup_date <= DATE '2025-12-31'
  AND (c.churn_date IS NULL OR c.churn_date > DATE '2025-12-31')
```

### 상담 만족도를 채널별로 (2025-12)
```sql
SELECT t.contact_channel,
       COUNT(*) AS responses,
       SUM(CASE WHEN s.csat >= 4 THEN 1 ELSE 0 END) AS satisfied
FROM support_tickets t
JOIN csat_survey s ON s.ticket_id = t.ticket_id
JOIN agents a ON a.agent_id = t.agent_id
WHERE t.created_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
  AND a.is_resigned = FALSE
GROUP BY t.contact_channel
ORDER BY t.contact_channel
```
정의서의 최소 표본(분모 300건)은 전체 값 기준이다. 채널별로 나누면 응답 수가 작아지니 `responses` 를 같이 보고 값을 해석한다.

---

## 문제 해결

### 자주 하는 실수
- **`is_churned` 로 지난 달을 센다**: 이 컬럼은 «지금 시점»의 상태다. 지난 달 월말 유지 고객을 세면 숫자가 크게 틀어진다(정의서 기록: 1월이 43,297 대신 37,093) → `signup_date` · `churn_date` 로 센다.
- **`usage_monthly.is_active` 로 활성 고객을 센다**: 523,825행이 전부 `true` 라 아무것도 구분하지 못한다 → 활성 고객 비율 정의서(로그인 8회 이상)를 쓴다.
- **`usage_monthly` 와 `support_tickets` 를 `customer_id` 로만 조인해 합계를 낸다**: 문의 건수만큼 청구 행이 복제된다(정의서 기록: 12월 합계 20.5% 부풀음) → 합계를 먼저 따로 내고 조인한다.
- **`usage_monthly` 의 첫 사용 월을 가입 월로 쓴다**: 기록이 2025-01부터라 1월에 기존 고객 전원이 첫 사용으로 잡힌다 → 가입일(`signup_date`)을 쓴다.
- **상담 만족도의 분모를 접수된 전체 문의로 한다**: 설문에 응답하지 않은 문의가 섞인다 → 설문 응답 문의만.
- **`year_month` 를 날짜처럼 계산한다**: 문자열이다.

### 알고 있어야 할 것
- 사용 기록이 없는 고객이 15명 있다(`customers` 50,000명 중 `usage_monthly` 는 49,985명). 사용량 기준 지표에서 이들은 행 자체가 없다.
- `customers.churn_date` 의 의미가 바뀌면(예: 재가입 고객의 해지일을 비움) 월말 유지 고객 수 · 월 청구 합계 · 활성 고객 비율 · 고객당 매출이 달라진다. 신규 가입 고객 수는 그대로다.

### 성능
- 이 데이터는 `usage_monthly`(약 52만 행), `funnel_events`(약 30만 행), `experiment_assignments`(약 26만 행), `sessions`(약 29만 행) 가 크다. 탐색할 때는 집계하거나 `LIMIT` 을 건다.
