# Career & Work — 개인 브랜딩 홈페이지

Astro 7 기반의 개인 브랜딩 홈페이지 스타터입니다. 한국어 페이지, 진로·취업·역량개발·일과 HRD 주제, Markdown 기반 콘텐츠 예제를 포함합니다.

## 저장소 구성

- `index.html`: 바로 확인할 수 있는 정적 홈페이지 미리보기
- `src/styles/global.css`: 미리보기의 반응형 스타일
- `career-work-site-source.tar.xz`: Astro 프로젝트 전체 원본 소스코드 압축 파일

## Vercel 정적 테스트 배포

현재 저장소는 `public/index.html`을 시작 페이지로 제공하는 정적 미리보기 버전입니다. Vercel에서 Framework Preset은 Other, Build Command는 비워 두고, Output Directory는 `public`으로 설정합니다. 저장소의 `vercel.json`에도 해당 출력 폴더가 설정되어 있습니다. 자세한 단계는 `DEPLOYMENT.md`를 확인하세요.

## Astro 프로젝트로 개발하기

1. `career-work-site-source.tar.xz` 파일을 내려받아 7-Zip 또는 tar 명령으로 압축을 풉니다.
2. 압축 안의 `career-work-site/` 폴더 안에 있는 파일과 폴더를 저장소 루트로 복사합니다. Windows 터미널에서는 `tar -xf career-work-site-source.tar.xz`로 풀 수 있습니다.
3. 로컬에서 Node.js 22.23.4 이상과 npm을 준비합니다.
4. 프로젝트 폴더에서 다음 명령을 실행합니다.

```bash
npm install
npm run dev
```

빌드 및 배포 전에는 다음 명령으로 확인합니다.

```bash
npm run build
npm run preview
```

Astro 원본 구조는 `src/pages`, `src/components`, `src/layouts`, `src/content/insights`를 포함합니다. 현재 원본 압축 파일은 저장소에 보관되어 있으며, Astro 빌드 파이프라인을 사용하려면 위 절차대로 압축을 풀어 저장소 루트에 배치해야 합니다.

## 콘텐츠 추가

Astro 원본을 사용하는 경우 `src/content/insights/` 폴더에 Markdown 파일을 추가하면 인사이트 목록과 상세 페이지에 반영됩니다.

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

## 개인 정보 및 브랜드 문구 수정

- `src/pages/about.astro`: 소개, 경력, 전문 분야
- `src/layouts/BaseLayout.astro`: 사이트 제목과 기본 설명
- `src/components/Header.astro`: 상단 메뉴 및 브랜드 표기
- `src/components/Footer.astro`: 하단 문구
- `astro.config.mjs`: 실제 도메인에 맞게 `site` 변경

현재 `Career & Work`는 임시 브랜드명입니다. 공개 전 실제 이름, 프로필, 경력, 연락처, SNS 링크로 교체하세요. 소속기관을 표시할 경우 기관의 공식 표기 및 공개 가능 여부를 확인하세요.

## 배포

현재 정적 미리보기의 Vercel 설정은 Framework Preset `Other`, Build Command 비움, Output Directory `public`입니다. Astro 원본으로 전환한 뒤에는 Framework Preset `Astro`, Build Command `npm run build`, Output Directory `dist`로 변경합니다.

## 참고

초기 버전에는 상담 신청 폼, 이메일 발송, 검색, 관리자 페이지가 포함되어 있지 않습니다. `Career & Work`는 임시 브랜드명이므로 공개 전 최종 브랜드와 개인정보를 확인하세요.
