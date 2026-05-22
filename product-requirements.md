# 우슐랭가이드 기획서

## 1. 프로젝트 개요

- 서비스명: 우슐랭가이드, Woochelin Guide
- 목적: 우아한테크코스 크루가 코치와 리뷰어의 스타일을 탐색하고, 익명 리뷰와 태그를 남기며, 코치 페르소나 기반 챗봇으로 가상 원온원을 체험할 수 있는 웹 서비스
- 대상 사용자: 우아한테크코스 크루
- 인증 정책: 로그인과 회원가입 없음
- 구현 범위:
  - Spring Boot 백엔드 API
  - Vite React 프론트엔드

## 2. 핵심 정책

### 2.1 익명 리뷰

- 사용자는 로그인 없이 리뷰를 작성한다.
- 리뷰 작성 시 닉네임과 삭제/수정용 비밀번호를 입력한다.
- 닉네임이 비어 있으면 `"익명"`으로 저장한다.
- 중복 닉네임은 허용한다.
- 비밀번호는 BCrypt로 해싱하여 저장한다.
- 리뷰 수정과 삭제는 작성 시 입력한 비밀번호가 일치해야 가능하다.

### 2.2 리뷰 삭제

- 리뷰 삭제는 소프트 딜리트로 처리한다.
- 삭제된 리뷰는 다음 응답과 통계에서 제외한다.
  - 상세 페이지 리뷰 목록
  - 평균 별점
  - 상위 태그 통계
  - 홈 최근 리뷰 피드

### 2.3 프로필 관리

- 코치와 리뷰어 프로필 생성/수정용 Admin API는 제공하지 않는다.
- 프로필은 DB 또는 초기 seed 데이터로 관리한다.
- 현재 앱은 `src/main/resources/static/coach`, `src/main/resources/static/reviewer` 이미지 파일을 기반으로 초기 프로필 데이터를 생성한다.

### 2.4 코치와 리뷰어 분리

- 코치와 리뷰어는 별도 엔티티, 별도 리뷰 테이블, 별도 태그 매핑 테이블로 관리한다.
- 코치 리뷰에는 코치 태그만 사용할 수 있다.
- 리뷰어 리뷰에는 리뷰어 태그만 사용할 수 있다.

### 2.5 태그 정책

- 리뷰 작성 시 선택 가능한 태그 수에는 제한이 없다.
- 목록과 상세 화면에서는 각 대상이 가장 많이 받은 태그 상위 3개만 노출한다.
- 태그는 시스템에 사전 정의된 값만 사용할 수 있다.

### 2.6 랭킹 정책

- 랭킹은 검색어가 아니라 상세 조회 로그 기준으로 산출한다.
- 다음 API 호출 시 조회 로그가 저장된다.
  - `GET /api/v1/coaches/{coachId}`
  - `GET /api/v1/reviewers/{reviewerId}`
- 최근 7일간의 조회 로그를 기준으로 랭킹을 계산한다.
- 홈 화면은 통합 Top 3, 코치 Top 3, 리뷰어 Top 3를 제공한다.

### 2.7 챗봇 정책

- 챗봇 대상은 코치만이다.
- 모든 코치는 `botId`와 `personaPrompt`를 가진다.
- 챗봇 요청은 단발 요청으로 처리한다.
- 프론트엔드는 현재 화면 안에서 코치별 메시지 히스토리를 유지한다.
- 서버는 대화 히스토리를 저장하지 않는다.
- Gemini API 키가 설정되어 있으면 Gemini API를 호출한다.
- Gemini API 키가 없거나 호출에 실패하면 `503 Service Unavailable`을 반환한다.

## 3. 파트 정책

백엔드는 다음 enum 값을 표준으로 사용한다.

| 표준 값 | 화면 표시 | 입력 alias |
| --- | --- | --- |
| `BACKEND` | `BE` | `backend`, `BE`, `back`, `백` |
| `FRONTEND` | `FE` | `frontend`, `FE`, `front`, `프론트` |
| `ANDROID` | `AOS` | `android`, `AOS`, `AN`, `안드` |
| `COMMON` | `CT` | `CT`, `common` |
| `SOFT_SKILL` | `Soft` | `SS`, `softskill`, `soft_skill` |

## 4. 주요 화면

### 4.1 홈

- 통합 Top 3 랭킹 표시
- 최근 리뷰 피드 표시
- 통합 검색 진입
- 챗봇 진입

### 4.2 코치 목록

- 코치 목록 조회
- 파트 필터 제공
- 카드 정보:
  - 프로필 이미지
  - 이름
  - 파트
  - 평균 별점
  - 상위 태그 3개

### 4.3 리뷰어 목록

- 리뷰어 목록 조회
- 파트 필터 제공
- 카드 정보:
  - 프로필 이미지
  - 이름
  - 파트
  - 평균 별점
  - 상위 태그 3개

### 4.4 상세

- 프로필 이미지
- 이름
- 파트
- 평균 별점
- 상위 태그 3개
- 슬랙 신청 버튼
  - 코치: 원온원 신청
  - 리뷰어: 커피챗 신청
- 리뷰 목록
- 리뷰 수정
- 리뷰 삭제

### 4.5 리뷰 작성

- 별점 1~5점
- 상세 후기
- 태그 선택
- 닉네임
- 삭제/수정용 비밀번호

### 4.6 통합 검색

- 코치와 리뷰어를 이름 기준으로 함께 검색한다.
- 검색 결과는 카드 목록 형태로 표시한다.

### 4.7 챗봇

- 모든 코치를 챗봇 대상으로 표시한다.
- 코치별 메시지 히스토리는 프론트엔드 state로 유지한다.
- 페이지 새로고침 시 히스토리는 초기화된다.

## 5. 초기 데이터

### 5.1 프로필 seed

- 코치 seed 경로: `src/main/resources/static/coach`
- 리뷰어 seed 경로: `src/main/resources/static/reviewer`
- 이미지 파일명에서 파트와 이름을 파싱한다.
- 프로필 이미지 URL은 다음 형식으로 저장한다.
  - 코치: `/coach/{filename}`
  - 리뷰어: `/reviewer/{filename}`

### 5.2 코치 페르소나 seed

- 페르소나 파일명 형식: `{코치명}_페르소나.md`
- 현재 제공된 페르소나 파일:
  - `검프_페르소나.md`
  - `류시_페르소나.md`
- 페르소나 파일이 없는 코치는 기본 코치 페르소나를 자동 생성한다.

## 6. 태그 사전

### 6.1 코치 태그

- 하드스킬
- 소프트스킬
- 성장
- 진로상담
- 포트폴리오
- 매운맛
- 순한맛
- 취업
- 직설적
- 부드러운
- 프로젝트 정리
- 장기적관점
- 목표 설정
- 격려 위주
- 공감능력
- 번아웃케어
- 회고 도움

### 6.2 리뷰어 태그

- 하드스킬
- 리뷰 늦음
- 리뷰 빠름
- 칼답
- 응답느림
- 해외직장
- 칭찬요정
- 객체지향
- ai친화적
- 질문 많음
- 꼼꼼함
- 간결함
- 사고유도
- 커피챗 호
- 커피챗 불호
- 따뜻한
- 차가운
- 머지 당함
- 머지 안해줌

## 7. API 요약

### 7.1 홈

- `GET /api/v1/home`
- 응답:
  - `weeklyRanking`: 최근 7일 통합 조회 Top 3
  - `weeklyCoachRanking`: 최근 7일 코치 조회 Top 3
  - `weeklyReviewerRanking`: 최근 7일 리뷰어 조회 Top 3
  - `recentReviews`: 최근 리뷰 목록

### 7.2 태그

- `GET /api/v1/tags?type=COACH`
- `GET /api/v1/tags?type=REVIEWER`

### 7.3 코치

- `GET /api/v1/coaches`
- `GET /api/v1/coaches?part=BACKEND`
- `GET /api/v1/coaches?keyword=검프`
- `GET /api/v1/coaches/{coachId}`
- `POST /api/v1/coaches/{coachId}/reviews`
- `PATCH /api/v1/coaches/{coachId}/reviews/{reviewId}`
- `DELETE /api/v1/coaches/{coachId}/reviews/{reviewId}`

### 7.4 리뷰어

- `GET /api/v1/reviewers`
- `GET /api/v1/reviewers?part=BACKEND`
- `GET /api/v1/reviewers?keyword=로빈`
- `GET /api/v1/reviewers/{reviewerId}`
- `POST /api/v1/reviewers/{reviewerId}/reviews`
- `PATCH /api/v1/reviewers/{reviewerId}/reviews/{reviewId}`
- `DELETE /api/v1/reviewers/{reviewerId}/reviews/{reviewId}`

### 7.5 통합 검색

- `GET /api/v1/search?keyword={keyword}`
- 코치와 리뷰어를 이름 기준으로 함께 검색한다.

### 7.6 챗봇

- `GET /api/v1/chatbot/trending`
- `POST /api/v1/chatbot/chat`

요청:

```json
{
  "botId": "gump",
  "message": "코딩이 너무 어려워요"
}
```

응답:

```json
{
  "reply": "..."
}
```

## 8. 에러 응답

공통 에러 응답 형식:

```json
{
  "message": "에러 메시지"
}
```

대표 상태 코드:

- `400 Bad Request`: 잘못된 요청, 검증 실패, 비밀번호 불일치, 잘못된 태그
- `404 Not Found`: 존재하지 않는 코치, 리뷰어, 리뷰, 챗봇
- `503 Service Unavailable`: Gemini API 키 미설정 또는 Gemini API 호출 실패

## 9. 검증 현황

자동 테스트는 단위 테스트와 통합 테스트로 구성한다.

검증 항목:

- 파트 alias 변환
- 리뷰 요청 정규화
- 리뷰 생성 정책
- 리뷰 수정 정책
- 리뷰 소프트 삭제
- 비밀번호 해싱
- 코치/리뷰어 태그 타입 검증
- seed 데이터 생성
- 목록/상세 API
- 상세 조회 기반 랭킹 로그
- 홈 랭킹
- 통합 검색
- Gemini API 키 미설정 시 503 응답

현재 기준 `./gradlew test` 통과.
