# 영전사 홈페이지 (yjs_Homepage)

전기·소방·정보통신 공사 홍보용 정적 웹사이트입니다. 기존 사이트 구조를 반영해 `site/pages/` 아래에 메뉴별 HTML을 두었습니다.

## 배포 구조 — 웹에 올라가는 것은 `site/` 하나뿐

Netlify는 [netlify.toml](netlify.toml)의 `publish = "site"` 설정에 따라 **`site/` 폴더만** yjselect.com에 배포합니다.
레포 루트의 문서·도구·원본 보관 폴더는 웹에 올라가지 않습니다.

- 홈페이지에 보여줄 파일은 **반드시 `site/` 안에** 둡니다.
- 이 레포는 **공개**입니다. `site/` 밖에 둬도 커밋하면 GitHub에서는 누구나 볼 수 있습니다. 원본 서류는 커밋하지 말고 `.gitignore`에 넣으세요.
- `.gitignore`는 **아직 커밋된 적 없는 파일에만** 효과가 있습니다. 이미 커밋된 파일은 `git rm --cached`로 추적을 해제해야 합니다.

## 바로 보기

- 메인: [site/index.html](site/index.html)을 브라우저로 엽니다.
- 로컬에서 `file://`로 열어도 동작합니다. (일부 브라우저에서 폰트만 CDN 의존)

## 폴더 안내

| 경로 | 설명 |
|------|------|
| [site/pages/](site/pages/) | 기업소개·실적·커뮤니티·채용·개인정보처리방침 |
| [site/assets/js/site-shell.js](site/assets/js/site-shell.js) | 하위 페이지 공통 헤더/푸터 |
| [site/assets/js/emailjs-form.js](site/assets/js/emailjs-form.js) | 문의·채용 폼 → EmailJS 전송 |
| [docs/SITE-STRUCTURE.md](docs/SITE-STRUCTURE.md) | 사이트맵(IA) 확정본 |
| [docs/CONTENT-ASSETS.md](docs/CONTENT-ASSETS.md) | 콘텐츠 수집 체크리스트 |
| [docs/PRELAUNCH-QA.md](docs/PRELAUNCH-QA.md) | 오픈 전 검수 |
| [docs/OPERATIONS-HANDOVER.md](docs/OPERATIONS-HANDOVER.md) | 운영·인수인계 |
| [tools/](tools/) | 성능 측정 스크립트 (배포 안 됨) |

> `docs/`에 나오는 `index.html`, `pages/…`, `assets/…` 경로는 모두 `site/` 기준입니다.

## 템플릿 라이선스

BizLand 템플릿 출처: [BootstrapMade](https://bootstrapmade.com/bizland-bootstrap-business-template/)
