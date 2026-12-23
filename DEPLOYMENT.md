# Vercel 배포 테스트

이 저장소의 첫 공개 테스트는 정적 미리보기 버전을 배포합니다.

## Vercel 프로젝트 설정

- Git Repository: `sam-3430/career-work-site`
- Production Branch: `main`
- Framework Preset: `Other`
- Root Directory: `./`
- Build Command: 비워 둠 (Override도 끔)
- Install Command: 비워 둠
- Output Directory: `public`
- Development Command: 비워 둠

저장소 루트의 `vercel.json`에도 Output Directory가 `public`으로 설정되어 있습니다.

## 첫 배포 후 확인

1. Vercel Deployment 상태가 Ready인지 확인합니다.
2. 배포 URL을 PC 브라우저에서 엽니다.
3. 좁은 모바일 화면에서도 상단 메뉴를 가로로 스크롤할 수 있는지 확인합니다.
4. 상단 메뉴의 소개·진로 탐색·취업 전략·역량 개발·일과 HRD·인사이트 링크가 해당 섹션으로 이동하는지 확인합니다.
5. 스타일시트 `/styles.css`가 200 응답으로 로드되는지 확인합니다.
6. 새 GitHub 커밋을 만들면 Vercel이 자동으로 새 배포를 시작하는지 확인합니다.

## Astro 원본으로 전환

`career-work-site-source.tar.xz`에는 Astro 원본이 보관되어 있습니다. Astro 앱으로 전환할 때는 원본 아카이브의 `career-work-site/` 내부 파일을 별도 디렉터리(예: `astro-app/`)로 복사하고, Vercel Root Directory를 `astro-app`으로 지정합니다. 이때 Framework Preset은 Astro, Build Command는 `npm run build`, Output Directory는 `dist`로 사용합니다.

현재 첫 테스트는 정적 미리보기이므로 Vercel에서 Astro 빌드를 실행하지 않습니다.
