# 엔터티와 관계

## 엔터티

| 엔터티 | 정의 | 기본 테이블 | ID | 비고 |
|---|---|---|---|---|
| 고객 | 가입한 사람 1명 | `customers` | `customer_id` (VARCHAR, 예 `C000001`~`C050000`) | 50,000행, 중복 없음 |
| 방문자 | 웹 방문자 1명 (가입 전 포함) | `sessions` | `visitor_id` | 고객과는 `customers.visitor_id` 로만 이어짐 |
| 상담원 | 문의를 처리하는 직원 1명 | `agents` | `agent_id` | 120행, 중복 없음 |
| 문의 | 상담 문의 1건 | `support_tickets` | `ticket_id` | 32,789행, 중복 없음 |
| 설문 | 상담 후 만족도 설문 1건 | `csat_survey` | `survey_id` | 9,687행, 중복 없음 |
| VOC | VOC 접수 1건 | `voc` | `voc_id` | 7,718행 (키 유일성은 확인하지 않음) |
| 캠페인 | 광고 캠페인 1개 | `campaigns` | `campaign_id` | 120행 |
| 실험 | A/B 실험 1개 | `experiments` | `experiment_id` | 5행 |

식별자가 여러 개인 엔터티: 고객은 `customer_id` 와 `visitor_id` 두 가지를 가진다. 지표에는 `customer_id` 를 쓰고, `visitor_id` 는 가입 전 행동(세션 · 퍼널 · 실험)을 볼 때만 쓴다.

## 관계 (조회로 확인한 것)

| 관계 | 조인 키 | 확인 결과 |
|---|---|---|
| 고객 1 → 문의 N | `support_tickets.customer_id` = `customers.customer_id` | 문의 32,789건 모두 고객과 이어짐, 고아 0 |
| 상담원 1 → 문의 N | `support_tickets.agent_id` = `agents.agent_id` | 문의 32,789건 모두 상담원과 이어짐, 고아 0 (상담원 120명 전원이 문의를 가짐) |
| 문의 1 → 설문 0..1 | `csat_survey.ticket_id` = `support_tickets.ticket_id` | 설문 9,687건 모두 문의와 이어짐, 문의 한 건에 설문 둘 이상인 경우 0 |
| 고객 1 → 설문 N | `csat_survey.customer_id` = `customers.customer_id` | 설문 9,687건 모두 고객과 이어짐. 설문의 고객은 해당 문의의 고객과 모두 같음 |
| 고객 1 → 월별 사용 N | `usage_monthly.customer_id` = `customers.customer_id` | 고아 0. (`customer_id`, `year_month`) 키 중복 0 |
| 고객 1 → VOC N | `voc.customer_id` = `customers.customer_id` | 고아 0 |
| 캠페인 1 → 고객 N | `customers.campaign_id` = `campaigns.campaign_id` | `campaign_id` 가 있는 고객은 모두 캠페인과 이어짐, 고아 0 |
| 방문자 → 고객 | `customers.visitor_id` = `sessions.visitor_id` | `visitor_id` 가 있는 고객(6,485명)은 모두 `sessions` 에 있고, `customers` 안에서 중복 없음 |

확인하지 않은 관계: `funnel_events` · `experiment_assignments` 와 `sessions` 의 연결, `ad_spend` · `sessions` 와 `campaigns` 의 연결. 조인하기 전에 확인한다.

## 조인할 때

- 문의와 사용량을 `customer_id` 로 바로 조인하면 한 고객의 문의 건수만큼 사용량 행이 복제된다. 합계는 조인 전에 따로 낸다.
- 문의 → 설문은 설문이 없는 문의가 대부분이다. 설문 응답 문의만 보려면 `JOIN`, 전체 문의에서 응답 여부를 보려면 `LEFT JOIN`.
