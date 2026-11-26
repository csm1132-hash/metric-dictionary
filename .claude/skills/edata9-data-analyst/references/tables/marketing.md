# 마케팅 · 퍼널 테이블

캠페인(`campaigns`) · 광고비(`ad_spend`) · 방문 세션(`sessions`) · 퍼널 이벤트(`funnel_events`) · 실험(`experiments`, `experiment_assignments`).
`metrics/` 정의서는 아직 이 영역의 지표를 다루지 않는다. 이 영역의 지표를 세 달라는 요청을 받으면 세지 말고, 정해야 할 가정을 먼저 묻는다.

## 기본 정보

이 영역의 키는 **`visitor_id`(방문자)** 다. 고객(`customer_id`)과 다르고, 가입한 고객 50,000명 중 방문자가 이어진 고객은 6,485명뿐이다.

## 표준 거르기

이 영역에서 항상 거는 조건을 정한 적이 없다. 정해진 것이 없음을 사용자에게 알리고 묻는다.

---

## campaigns
**한 줄**: 캠페인 1개 · 120행

| 컬럼 | 타입 | 설명 |
|---|---|---|
| campaign_id | VARCHAR | 캠페인 ID (`customers.campaign_id` 가 이 값을 가리킴) |
| campaign_name | VARCHAR | 캠페인 이름 |
| acquisition_channel | VARCHAR | 유입 채널 |
| objective | VARCHAR | 목표 |
| start_date | DATE | 시작일 |
| end_date | DATE | 종료일 |
| target_segment | VARCHAR | 타깃 |
| total_budget | INTEGER | 총 예산 |

## ad_spend
**한 줄**: 캠페인 × 일 · 5,984행

| 컬럼 | 타입 | 설명 |
|---|---|---|
| campaign_id | VARCHAR | 캠페인 ID |
| spend_date | DATE | 날짜 |
| impressions | BIGINT | 노출 수 |
| clicks | BIGINT | 클릭 수 |
| spend | BIGINT | 광고비 |

## sessions
**한 줄**: 방문 세션 1회 · 294,064행

| 컬럼 | 타입 | 설명 |
|---|---|---|
| session_id | VARCHAR | 세션 ID |
| visitor_id | VARCHAR | 방문자 ID |
| session_date | DATE | 세션 날짜 |
| acquisition_channel | VARCHAR | 유입 채널 |
| campaign_id | VARCHAR | 유입 캠페인 |
| device | VARCHAR | 기기 |
| is_first_visit | BOOLEAN | 첫 방문 여부 |
| duration_sec | BIGINT | 체류 시간(초) |

## funnel_events
**한 줄**: 퍼널 단계 도달 1건 · 301,053행

| 컬럼 | 타입 | 설명 |
|---|---|---|
| event_id | VARCHAR | 이벤트 ID |
| visitor_id | VARCHAR | 방문자 ID |
| session_id | VARCHAR | 세션 ID |
| event_timestamp | TIMESTAMP_NS | 도달 시각 |
| event_date | DATE | 도달 날짜 |
| funnel_step | VARCHAR | 단계 이름 |
| step_order | BIGINT | 단계 순서 |

**퍼널 단계(순서)**: 랜딩방문(1) → 요금제조회(2) → 신청시작(3) → 신청완료(4) → 개통(5) → 첫결제(6)

## experiments
**한 줄**: 실험 1개 · 5행

| 컬럼 | 타입 | 설명 |
|---|---|---|
| experiment_id | VARCHAR | 실험 ID |
| experiment_name | VARCHAR | 실험 이름 |
| hypothesis | VARCHAR | 가설 |
| target_funnel_step | VARCHAR | 대상 퍼널 단계 |
| primary_metric | VARCHAR | 주 지표 (값: 신청 완료율 · 조회 전환율 · 신청 시작률) |
| guardrail_metric | VARCHAR | 가드레일 지표 |
| start_date | VARCHAR | 시작일 — **문자열** |
| end_date | VARCHAR | 종료일 — **문자열** |

## experiment_assignments
**한 줄**: 실험 × 방문자 · 257,395행

| 컬럼 | 타입 | 설명 |
|---|---|---|
| experiment_id | VARCHAR | 실험 ID |
| visitor_id | VARCHAR | 방문자 ID |
| variant | VARCHAR | 배정된 그룹 |
| assigned_at | DATE | 배정일 |

---

## 확인하지 않은 것

- 키의 유일성: `sessions.session_id`, `funnel_events.event_id`, `campaigns.campaign_id`
- 연결: `funnel_events.session_id` ↔ `sessions`, `ad_spend.campaign_id` · `sessions.campaign_id` ↔ `campaigns`, `experiment_assignments.visitor_id` ↔ `sessions`
- 같은 방문자가 같은 퍼널 단계에 여러 번 도달하는지(중복 도달)

이 표들로 비율을 계산하기 전에 위를 조회로 확인한다.

## 자주 하는 실수

1. **방문자 수를 고객 수처럼 말한다** — 가입하지 않은 방문자가 대부분이다.
2. **`experiments.start_date` · `end_date` 를 날짜처럼 비교한다** — 문자열이다.
