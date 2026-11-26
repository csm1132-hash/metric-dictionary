# 지표 — 정의서 요약

값을 셀 때는 `metrics/*.json` 정의서의 `sql` 을 쓴다. 이 파일은 요약이고, 정의서와 다르면 **정의서가 맞다**.
`{month}` · `{month_start}` · `{month_end}` 는 기준월로 바꾼다.

| 지표 | 정의서 파일 | id | 종류 | 단위 |
|---|---|---|---|---|
| 신규 가입 고객 수 | `신규_가입_고객.json` | `new_customers` | 기본 | 명 |
| 월말 유지 고객 수 | `월말_유지_고객_수.json` | `month_end_retained_customers` | 기본 | 명 |
| 활성 고객 비율 | `활성_고객_비율.json` | `active_customer_ratio` | 기본 | % |
| 월 청구 합계 | `월_청구_합계.json` | `monthly_billing_total` | 기본 | 원 |
| 고객당 매출 | `고객당_매출.json` | `revenue_per_customer` | 파생 | 원 |
| 상담 만족도 | `상담_만족도.json` | `csat_satisfaction_rate` | 기본 | % |

## 신규 가입 고객 수 (`new_customers`)
- **정의**: 가입일이 그 달 안에 있는 고객 수.
- **공식**: `COUNT(*) FROM customers WHERE signup_date BETWEEN 월초 AND 말일`
- **출처**: `customers.signup_date`
- **주의**: 가입 신청을 시작했다가 끝내지 않은 방문자는 알 수 없다.

## 월말 유지 고객 수 (`month_end_retained_customers`)
- **정의**: 그 달 마지막 날에 가입 상태인 고객 수.
- **공식**: `COUNT(*) FROM customers WHERE signup_date <= 말일 AND (churn_date IS NULL OR churn_date > 말일)`
- **출처**: `customers.signup_date`, `customers.churn_date`
- **주의**: 해지일이 **말일 당일**인 고객은 유지 고객이 아니다. `is_churned` 는 지금 시점 상태라 쓰지 않는다.

## 활성 고객 비율 (`active_customer_ratio`)
- **정의**: 월말 유지 고객 중 그 달 앱 로그인이 8회 이상인 고객의 비율.
- **분자**: 월말 유지 고객 중 `usage_monthly.app_login_count >= 8` 인 고객 수 (그 달 `year_month` 행).
- **분모**: 월말 유지 고객 수.
- **최소 표본**: 분모 1,000. 요금제별로 나눌 때 몇십 명 차이로 비율이 흔들리지 않게.
- **버린 정의**: 청구가 있는 고객(그 달 중간 해지 고객까지 셈), 데이터 사용 5GB 이상(해지와 관계 없음), 로그인 11회 이상(비활성이 너무 커짐).

## 월 청구 합계 (`monthly_billing_total`)
- **정의**: 그 달 `billing_amount` 합계 중 월말 유지 고객의 청구만 더한 값.
- **공식**: `SUM(u.billing_amount)` — `usage_monthly u JOIN customers c`, `year_month = 그 달`, 월말 유지 조건.
- **주의**: 수납(실제로 받았는지)은 알 수 없다. `support_tickets` 와 `customer_id` 로 조인해 더하면 행이 복제된다.
- **참고**: 제외 문장은 «그 달 말일 **전에** 해지한 고객»이지만 SQL 은 말일 당일 해지 고객도 뺀다. 둘이 어긋나는지는 정의서를 쓴 사람이 가려야 한다.

## 고객당 매출 (`revenue_per_customer`, 파생)
- **정의**: 월 청구 합계 ÷ 월말 유지 고객 수.
- **입력**: `monthly_billing_total`, `month_end_retained_customers` (SQL 없이 둘을 가져다 쓴다).
- **버린 정의**: 분모를 그 달 청구가 있는 고객 수로(중간 해지 고객이 섞임), 분모를 가입 고객 전체로(이미 해지한 고객이 섞임).

## 상담 만족도 (`csat_satisfaction_rate`)
- **정의**: 설문에 응답한 문의 중 만족한(csat 4점 이상) 문의의 비율.
- **분자**: 그 달 접수된 문의 중 설문에 응답했고 `csat >= 4` 인 문의 수.
- **분모**: 그 달 접수된 문의 중 설문에 응답한 문의 수.
- **기간**: 문의 접수일(`support_tickets.created_date`) 기준 월.
- **제외**: 퇴사한 상담원(`agents.is_resigned = TRUE`)이 한 문의.
- **최소 표본**: 분모 300건. 채널별로 나눠 볼 때 응답 몇십 건 차이로 비율이 흔들리지 않게.
- **버린 정의**: 분모를 접수된 전체 문의로, 분자를 5점만으로.
- **2025-12 값**: 532 ÷ 769 = 69.18% (이 대화에서 센 값).
- **읽는 법**: 고객 열 명 중 몇 명이 아니라 **문의 건수** 기준이고, 설문에 응답하지 않은 고객의 만족도는 알 수 없다.
