# 상담 테이블

상담 문의(`support_tickets`), 만족도 설문(`csat_survey`), 상담원(`agents`), VOC(`voc`). 상담 만족도 지표가 앞의 세 표에서 나온다.

## 기본 정보

**«문의»**는 고객이 상담을 요청한 1건이다. 문의마다 상담원이 한 명 있고, 설문은 문의에 **0건 또는 1건** 붙는다. 설문은 문의 32,789건 중 9,687건에만 있다.

## 표준 거르기

상담 만족도는 퇴사한 상담원의 문의를 뺀다.
```sql
JOIN agents a ON a.agent_id = t.agent_id
WHERE a.is_resigned = FALSE
```

---

## support_tickets
**위치**: `data/support_tickets.parquet`
**한 줄**: 문의 1건 · 32,789행
**기본 키**: `ticket_id` (중복 없음)
**기간**: 접수일 2025-01-01 ~ 2025-12-31

| 컬럼 | 타입 | 설명 | 주의 |
|---|---|---|---|
| **ticket_id** | VARCHAR | 문의 ID | |
| **customer_id** | VARCHAR | 문의한 고객 | `customers` 와 모두 이어짐 |
| **agent_id** | VARCHAR | 처리한 상담원 | `agents` 와 모두 이어짐 |
| **created_date** | DATE | 접수일 | 상담 만족도의 **기준 날짜** |
| contact_channel | VARCHAR | 접수 채널 | 값: 챗봇 · 전화 · 앱 · 이메일 |
| ticket_category | VARCHAR | 문의 분류 | 값: 해지 · 가입변경 · 요금 · 품질 · 기타 |
| duration_min | INTEGER | 상담 시간(분) | |
| resolution_hours | DOUBLE | 해결까지 걸린 시간 | 결측 0 |
| status | VARCHAR | 처리 상태 | 값: 보류 · 완료 · 진행중 |
| is_recontact | BOOLEAN | 재문의 여부 | |

---

## csat_survey
**위치**: `data/csat_survey.parquet`
**한 줄**: 설문 1건 · 9,687행
**기본 키**: `survey_id` (중복 없음)
**기간**: 설문일 2025-01-02 ~ **2026-01-03**

| 컬럼 | 타입 | 설명 | 주의 |
|---|---|---|---|
| **survey_id** | VARCHAR | 설문 ID | |
| **ticket_id** | VARCHAR | 대상 문의 | 문의 한 건에 설문 최대 1건 |
| customer_id | VARCHAR | 응답한 고객 | 해당 문의의 고객과 같음 |
| survey_date | DATE | 설문일 | 월 귀속에 쓰지 않는다 |
| **csat** | INTEGER | 만족도 점수 | 1~5, 결측 없음. «만족» = 4점 이상 |
| nps | INTEGER | NPS 점수 | 0~10, 결측 없음. 상담 만족도 정의서에서는 쓰지 않음 |
| comment | VARCHAR | 자유 의견 | |

---

## agents
**위치**: `data/agents.parquet`
**한 줄**: 상담원 1명 · 120행
**기본 키**: `agent_id` (중복 없음)

| 컬럼 | 타입 | 설명 | 주의 |
|---|---|---|---|
| **agent_id** | VARCHAR | 상담원 ID | |
| team | VARCHAR | 소속 팀 | 값: 품질팀 · 가입팀 · 요금팀 · 해지방어팀 · 일반 |
| hire_date | DATE | 입사일 | |
| job_satisfaction | DOUBLE | 직무 만족도 | 고객 만족도(csat)와 다르다 |
| burnout_score | DOUBLE | 소진 점수 | |
| training_hours | DOUBLE | 교육 시간 | |
| **is_resigned** | BOOLEAN | 퇴사 여부 | TRUE 13명, 결측 0. 상담 만족도에서 이 상담원의 문의를 뺀다 |

---

## voc
**위치**: `data/voc.parquet`
**한 줄**: VOC 접수 1건 · 7,718행

| 컬럼 | 타입 | 설명 | 주의 |
|---|---|---|---|
| voc_id | VARCHAR | VOC ID | |
| customer_id | VARCHAR | 고객 | `customers` 와 모두 이어짐 |
| received_date | DATE | 접수일 | |
| contact_channel | VARCHAR | 접수 채널 | |
| voc_type | VARCHAR | 유형 | 값: 문의 · 칭찬 · 불만 · 제안 |
| voc_category | VARCHAR | 분류 | |
| content | VARCHAR | 내용 | 자유 텍스트 |
| sentiment | VARCHAR | 감성 | 값: 중립 · 부정 · 긍정 |

`voc` 와 `support_tickets` 가 서로 이어지는 키는 이 표에 없다. 둘을 같은 사건으로 연결하지 않는다.

---

## 자주 쓰는 쿼리

### 상담 만족도 (2025-12) — 정의서 SQL
```sql
SELECT
  (SELECT COUNT(*) FROM support_tickets t
     JOIN csat_survey s ON s.ticket_id = t.ticket_id
     JOIN agents a ON a.agent_id = t.agent_id
   WHERE t.created_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
     AND a.is_resigned = FALSE AND s.csat >= 4) AS numerator,
  (SELECT COUNT(*) FROM support_tickets t
     JOIN csat_survey s ON s.ticket_id = t.ticket_id
     JOIN agents a ON a.agent_id = t.agent_id
   WHERE t.created_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
     AND a.is_resigned = FALSE) AS denominator
```
이 대화에서 센 값: 분자 532, 분모 769 (69.18%).

### 설문 응답률 (접수 월별)
```sql
SELECT strftime(t.created_date, '%Y-%m') AS month,
       COUNT(*) AS tickets,
       COUNT(s.ticket_id) AS surveyed
FROM support_tickets t
LEFT JOIN csat_survey s ON s.ticket_id = t.ticket_id
GROUP BY 1
ORDER BY 1
```

---

## 자주 하는 실수

1. **상담 만족도를 «고객 열 명 중 몇 명»으로 말한다** — 문의 건수 기준이다.
2. **분모를 접수된 전체 문의로 한다** — 응답하지 않은 문의가 섞인다.
3. **설문일로 월을 나눈다** — 문의 접수일(`created_date`)로 나눈다. 설문일은 다음 해 1월까지 이어진다.
4. **5점만 만족으로 센다** — 4점 이상이다.
5. **`agents` 를 조인하지 않는다** — 퇴사한 상담원의 문의가 섞인다.
