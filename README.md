# Career & Work — 개인 브랜딩 홈페이지

Astro 7 기반의 정적 홈페이지 스타터 프로젝트입니다. 한국어 반응형 페이지, 소개·진로 탐색·취업 전략·역량 개발·일과 HRD·인사이트 메뉴와 Markdown 기반 글 관리 예제를 포함합니다.

## 1. 요구 환경

- Node.js 22.23.4 이상 권장 (Astro 7 기준)
- npm
- GitHub 계정
- Vercel 계정(배포 시)

## 2. 로컬 실행

```bash
npm install
npm run dev
```

터미널에 표시되는 로컬 주소(기본값 `http://localhost:4321`)로 접속합니다.

## 3. 빌드 확인

```bash
npm run build
npm run preview
```

## 4. 콘텐츠 추가

`src/content/insights/` 폴더에 `.md` 파일을 추가합니다.

```md
---
title: "글 제목"
description: "목록에 표시할 짧은 설명"
category: "CAREER DEVELOPMENT"
pubDate: 2026-12-23
tags: [커리어, 진로]
featured: false
---

본문을 Markdown으로 작성합니다.
```

저장하면 인사이트 목록 및 글 상세 페이지가 자동 생성됩니다.

## 5. 개인 정보 및 브랜드 문구 수정

- `src/pages/about.astro`: 소개, 경력, 전문 분야
- `src/layouts/BaseLayout.astro`: 사이트 제목과 기본 설명
- `src/components/Header.astro`: 상단 메뉴 및 브랜드 표기
- `src/components/Footer.astro`: 하단 문구
- `astro.config.mjs`: 실제 도메인을 구매한 후 `site` 값을 수정

현재 `Career & Work`는 임시 브랜드명입니다. 공개 전 실제 이름, 프로필, 경력, 연락처, SNS 링크로 교체하세요. 소속기관을 표시할 경우 기관의 공식 표기 및 공개 가능 여부를 확인하세요.

## 6. GitHub 저장소

저장소: https://github.com/sam-3430/career-work-site

## 7. Vercel 배포

1. Vercel에 로그인하고 `Add New → Project`를 선택합니다.
2. GitHub 계정을 연결하고 `career-work-site` 저장소를 가져옵니다.
3. Framework Preset이 Astro인지 확인합니다.
4. Build Command는 `npm run build`, Output Directory는 `dist`로 설정합니다.
5. Deploy를 선택합니다.
6. 배포 후 생성된 `*.vercel.app` 주소에서 사이트를 확인합니다.
7. 도메인 구매 후 Vercel 프로젝트의 Settings → Domains에서 연결합니다.

## 프로젝트 구조

```text
career-work-site/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   ├── content/insights/
│   ├── layouts/
│   ├── pages/
│   └── styles/
├── astro.config.mjs
└── package.json
```

## 참고

- 이 프로젝트는 정적 콘텐츠 중심의 초기 버전입니다.
- 상담 신청 폼, 이메일 발송, 검색, 관리자 페이지는 아직 포함하지 않았습니다.
- `astro.config.mjs`의 도메인은 실제 도메인 구매 후 변경해야 합니다.
