# 추억 가계부 — Frontend

> 오늘의 소비 기록과 그날의 추억(일기·사진)을 한 장의 카드로 남기는 가계부 웹 앱의 **프론트엔드**입니다.

- 백엔드: [junhyeok0929/accountbook-backend](https://github.com/junhyeok0929/accountbook-backend) (Spring Boot REST API, 기본 포트 8088)
- 개인 프로젝트로 기획과 프론트엔드 개발을 진행했습니다.

---

## ✨ 주요 화면과 기능

| 경로 | 화면 | 내용 |
|---|---|---|
| `/login`, `/signup` | 로그인 · 회원가입 | 이메일·비밀번호(·닉네임)로 가입/로그인. 로그인 성공 시 JWT(`accessToken`)를 `localStorage`에 저장 |
| `/` | 월간 홈 | 월 이동, 자산 요약(수입 − 지출), 목표 예산 사용량 게이지, 카테고리별 지출 파이 차트, 날짜별 기록 목록 |
| `/transactions/new`, `/transactions/edit/:id` | 거래 등록 · 수정 | 날짜·유형(수입/지출)·금액·카테고리 입력, 일기 제목·내용과 사진 한 장 첨부 |
| `/search` | 추억 검색 | 입력 후 500ms 디바운스로 검색 API 호출 (카테고리·일기 제목·일기 내용) |
| `/favorites` | 즐겨찾기 | 자주 쓰는 거래를 템플릿으로 저장. 누르면 금액·카테고리·유형이 채워진 등록 화면으로 이동 |

- **사진 업로드**: 선택한 이미지를 `POST /api/transactions/upload`로 올려 파일명을 받고, 거래 저장 시 `imageUrl`로 함께 보냅니다. 목록에서는 폴라로이드 카드 스타일로 보여 줍니다.
- **예산 게이지**: 월 목표 예산을 화면에서 설정하면 지출 비율을 `LinearProgress`로 표시하고, 80%를 넘으면 경고 색으로 바뀝니다. (현재 화면 상태로만 유지되어 새로고침하면 기본값 1,000,000원으로 초기화됩니다.)
- **디자인**: 'Butter Yellow' MUI 커스텀 테마, 아이폰 프레임 레이아웃과 하단 플로팅 탭 바, 계절별 배경 효과(`SeasonalBackground`), `framer-motion` 목록 전환 애니메이션

## 🛠 Tech Stack

| 구분 | 사용 기술 |
|---|---|
| 언어 | JavaScript |
| UI 라이브러리 | React 19.2.0 (Create React App / react-scripts 5.0.1) |
| 라우팅 | react-router-dom 7 |
| UI 컴포넌트 | MUI (`@mui/material` 5, `@mui/icons-material`, Emotion), `src/theme.js` 커스텀 테마 |
| 애니메이션 | framer-motion 12 |
| 차트 | recharts 3 |
| HTTP | axios 1 (`src/api.js` 공통 인스턴스, 요청 인터셉터에서 `Authorization: Bearer {token}` 자동 주입) |
| 날짜 | moment |

## 📂 폴더 구조

```text
src/
├── api.js                     # axios 인스턴스 (baseURL: REACT_APP_API_URL) + 토큰 인터셉터
├── App.js                     # 라우트, 로그인 상태, 하단 탭 바, 계절 테마
├── theme.js                   # MUI 커스텀 테마
├── components/
│   ├── SeasonalBackground.js  # 계절별 배경 효과
│   └── TransactionItem.js     # 거래 + 일기 + 사진 카드
└── pages/
    ├── Login.js / SignUp.js
    ├── TransactionList.js     # 월간 홈 (요약·예산·파이 차트·목록)
    ├── TransactionForm.js     # 거래·일기·사진 등록/수정
    ├── Search.js              # 추억 검색
    └── Favorites.js           # 즐겨찾기 템플릿
```

## ⚙️ 실행하기

### 1. 사전 준비

- Node.js 18~20, npm
- 백엔드 서버([accountbook-backend](https://github.com/junhyeok0929/accountbook-backend)) 실행

### 2. 환경 변수

프로젝트 루트에 `.env` 파일을 만들고 백엔드 주소를 지정합니다.

```bash
REACT_APP_API_URL=http://localhost:8088
```

| 변수 | 설명 | 기본값 |
|---|---|---|
| `REACT_APP_API_URL` | 백엔드 API base URL | `http://localhost:8088` |

> 사진 조회도 같은 주소의 `/uploads/{파일명}` 경로를 사용합니다. 백엔드의 `CORS_ALLOWED_ORIGINS`에 프론트 주소(기본 `http://localhost:3000`)가 포함되어 있어야 합니다.

### 3. 설치 및 실행

```bash
npm install
npm start     # http://localhost:3000
```

빌드:

```bash
npm run build
```

## 📌 알려진 한계 / 개선 예정

- 토큰이 1시간 뒤 만료되면 인증이 풀리므로 다시 로그인해야 합니다.
- 예산은 서버에 저장하지 않고 화면 상태로만 관리합니다.
- 자동화된 테스트는 기본 `App.test.js` 하나만 있습니다.
