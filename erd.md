# 우슐랭가이드 ERD 명세

## 1. 개요

우슐랭가이드는 코치와 리뷰어를 별도 도메인으로 분리한다.

주요 설계 원칙:

- 코치와 리뷰어 프로필은 별도 테이블로 관리한다.
- 코치 리뷰와 리뷰어 리뷰는 별도 테이블로 관리한다.
- 태그는 공통 사전 테이블을 사용하되 `target_type`으로 코치/리뷰어 태그를 구분한다.
- 리뷰와 태그는 다대다 매핑으로 연결한다.
- 리뷰 삭제는 소프트 딜리트로 처리한다.
- 랭킹은 상세 조회 로그인 `search_log`를 기준으로 산출한다.

## 2. ERD

```mermaid
erDiagram
    coach ||--o{ coach_review : has
    reviewer ||--o{ reviewer_review : has
    coach_review }o--o{ tag : uses
    reviewer_review }o--o{ tag : uses

    coach {
        bigint id PK
        varchar name UK
        varchar part
        varchar profile_image_url
        varchar slack_url
        varchar bot_id UK
        text persona_prompt
        datetime created_at
        datetime updated_at
    }

    reviewer {
        bigint id PK
        varchar name UK
        varchar part
        varchar profile_image_url
        varchar slack_url
        datetime created_at
        datetime updated_at
    }

    coach_review {
        bigint id PK
        bigint coach_id FK
        varchar nickname
        varchar password
        int rating
        text content
        datetime created_at
        datetime deleted_at
    }

    reviewer_review {
        bigint id PK
        bigint reviewer_id FK
        varchar nickname
        varchar password
        int rating
        text content
        datetime created_at
        datetime deleted_at
    }

    tag {
        bigint id PK
        varchar target_type
        varchar name
    }

    coach_review_tag_map {
        bigint review_id FK
        bigint tag_id FK
    }

    reviewer_review_tag_map {
        bigint review_id FK
        bigint tag_id FK
    }

    search_log {
        bigint id PK
        varchar keyword
        varchar target_type
        bigint target_id
        datetime created_at
    }
```

## 3. 테이블 명세

### 3.1 `coach`

코치 프로필과 챗봇 페르소나 정보를 저장한다.

| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| `id` | BIGINT | PK, Auto Increment | 코치 ID |
| `name` | VARCHAR | NOT NULL, UNIQUE | 코치 이름 |
| `part` | VARCHAR | NOT NULL | 파트 enum |
| `profile_image_url` | VARCHAR | NOT NULL | 프로필 이미지 URL |
| `slack_url` | VARCHAR | NOT NULL | 원온원 신청용 Slack URL |
| `bot_id` | VARCHAR | NOT NULL, UNIQUE | 챗봇 식별자 |
| `persona_prompt` | TEXT | NOT NULL | Gemini system prompt |
| `created_at` | DATETIME | NOT NULL | 생성 시각 |
| `updated_at` | DATETIME | NOT NULL | 수정 시각 |

### 3.2 `reviewer`

리뷰어 프로필 정보를 저장한다.

| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| `id` | BIGINT | PK, Auto Increment | 리뷰어 ID |
| `name` | VARCHAR | NOT NULL, UNIQUE | 리뷰어 이름 |
| `part` | VARCHAR | NOT NULL | 파트 enum |
| `profile_image_url` | VARCHAR | NOT NULL | 프로필 이미지 URL |
| `slack_url` | VARCHAR | NOT NULL | 커피챗 신청용 Slack URL |
| `created_at` | DATETIME | NOT NULL | 생성 시각 |
| `updated_at` | DATETIME | NOT NULL | 수정 시각 |

### 3.3 `coach_review`

코치 리뷰를 저장한다.

| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| `id` | BIGINT | PK, Auto Increment | 코치 리뷰 ID |
| `coach_id` | BIGINT | FK, NOT NULL | `coach.id` 참조 |
| `nickname` | VARCHAR | NOT NULL | 작성자 닉네임 |
| `password` | VARCHAR | NOT NULL | BCrypt 해시 비밀번호 |
| `rating` | INT | NOT NULL | 별점, 1~5 |
| `content` | TEXT | NOT NULL | 리뷰 내용 |
| `created_at` | DATETIME | NOT NULL | 작성 시각 |
| `deleted_at` | DATETIME | NULL | 소프트 삭제 시각 |

정책:

- `deleted_at`이 `NULL`인 리뷰만 활성 리뷰로 취급한다.
- 삭제된 리뷰는 조회, 평균 별점, 태그 통계, 최근 리뷰에서 제외한다.

### 3.4 `reviewer_review`

리뷰어 리뷰를 저장한다.

| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| `id` | BIGINT | PK, Auto Increment | 리뷰어 리뷰 ID |
| `reviewer_id` | BIGINT | FK, NOT NULL | `reviewer.id` 참조 |
| `nickname` | VARCHAR | NOT NULL | 작성자 닉네임 |
| `password` | VARCHAR | NOT NULL | BCrypt 해시 비밀번호 |
| `rating` | INT | NOT NULL | 별점, 1~5 |
| `content` | TEXT | NOT NULL | 리뷰 내용 |
| `created_at` | DATETIME | NOT NULL | 작성 시각 |
| `deleted_at` | DATETIME | NULL | 소프트 삭제 시각 |

정책:

- `deleted_at`이 `NULL`인 리뷰만 활성 리뷰로 취급한다.
- 삭제된 리뷰는 조회, 평균 별점, 태그 통계, 최근 리뷰에서 제외한다.

### 3.5 `tag`

리뷰 작성 시 선택 가능한 태그 사전을 저장한다.

| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| `id` | BIGINT | PK, Auto Increment | 태그 ID |
| `target_type` | VARCHAR | NOT NULL | `COACH` 또는 `REVIEWER` |
| `name` | VARCHAR | NOT NULL | 태그명 |

유니크 제약:

- `target_type`, `name`

정책:

- 코치 리뷰에는 `target_type = COACH` 태그만 사용할 수 있다.
- 리뷰어 리뷰에는 `target_type = REVIEWER` 태그만 사용할 수 있다.

### 3.6 `coach_review_tag_map`

코치 리뷰와 태그의 다대다 관계를 저장한다.

| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| `review_id` | BIGINT | FK | `coach_review.id` 참조 |
| `tag_id` | BIGINT | FK | `tag.id` 참조 |

### 3.7 `reviewer_review_tag_map`

리뷰어 리뷰와 태그의 다대다 관계를 저장한다.

| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| `review_id` | BIGINT | FK | `reviewer_review.id` 참조 |
| `tag_id` | BIGINT | FK | `tag.id` 참조 |

### 3.8 `search_log`

상세 조회 로그를 저장한다.

| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| `id` | BIGINT | PK, Auto Increment | 로그 ID |
| `keyword` | VARCHAR | NULL | 현재 구현에서는 조회 대상 이름 저장 |
| `target_type` | VARCHAR | NOT NULL | `COACH` 또는 `REVIEWER` |
| `target_id` | BIGINT | NOT NULL | 조회 대상 ID |
| `created_at` | DATETIME | NOT NULL | 로그 생성 시각 |

정책:

- `GET /api/v1/coaches/{coachId}` 호출 시 코치 조회 로그를 저장한다.
- `GET /api/v1/reviewers/{reviewerId}` 호출 시 리뷰어 조회 로그를 저장한다.
- 최근 7일 로그를 기준으로 랭킹을 산출한다.

## 4. Enum 명세

### 4.1 `TargetType`

| 값 | 설명 |
| --- | --- |
| `COACH` | 코치 |
| `REVIEWER` | 리뷰어 |

### 4.2 `Part`

| 값 | 설명 |
| --- | --- |
| `BACKEND` | 백엔드 |
| `FRONTEND` | 프론트엔드 |
| `ANDROID` | 안드로이드 |
| `COMMON` | 공통/CT |
| `SOFT_SKILL` | 소프트스킬 |

## 5. 주요 조회/통계 규칙

### 5.1 평균 별점

- 활성 리뷰만 계산한다.
- 리뷰가 없으면 `0.0`을 반환한다.
- 소수점 첫째 자리로 반올림한다.

### 5.2 상위 태그

- 활성 리뷰의 태그만 집계한다.
- 태그별 선택 횟수를 기준으로 내림차순 정렬한다.
- 동률이면 태그 ID 오름차순으로 정렬한다.
- 목록과 상세 응답에서는 상위 3개만 반환한다.

### 5.3 최근 리뷰

- 활성 리뷰만 포함한다.
- 코치 리뷰와 리뷰어 리뷰를 합쳐 최신순으로 정렬한다.
- 최대 10개를 반환한다.

### 5.4 랭킹

- `search_log.created_at >= 현재 시각 - 7일` 조건으로 집계한다.
- `target_type`, `target_id` 기준으로 그룹화한다.
- 조회 수 내림차순, 대상 ID 오름차순으로 정렬한다.
- 홈 화면은 통합 Top 3, 코치 Top 3, 리뷰어 Top 3를 반환한다.
