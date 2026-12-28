# AITECH — 엄순현 · 에이아이테크(AITECH) 글로벌 홈페이지

엄순현(AITECH 대표 · AI융합 교수 · 컨설턴트 · 작가)의 강연 · 자문 · 협업 문의를 위한 공식 글로벌 홈페이지입니다.
GitHub Pages로 무료 호스팅되며, 단일 HTML 파일(`index.html`)로 완전히 자립적으로 동작합니다(외부 폰트·스크립트·이미지 의존성 없음).

## 라이브 주소

- **홈페이지:** https://sheom5133.github.io/aitech-homepage/
- **저장소:** https://github.com/sheom5133/aitech-homepage

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 홈페이지 본문 (KO/EN 한영 전환 · 반응형 · 접근성 대응, 단일 파일) |
| `ax-rd-collage.jpg` | `#research` 대표 이미지 (5개 AI 융합연구 분야 콜라주, 1344×756) |
| `buckingham-bg.jpg` | Hero 배경 — 국기 제거 본 버킹엄궁전 사진 (1600×717, q86) |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 정적 파일을 그대로 서빙 |
| `README.md` | 이 문서 |

## 구성 (스크롤 순서)

1. **Hero** — 좌측 유리질감 "The Four Promises" 패널(Dignity & Insight · Center & Synthesis · Trust & Dialogue · Approachable & Sharp) + 우측 **AITECH** 회사 역량·역할(AX Strategy & Advisory · Executive & Enterprise AI Education · AI Agents & Vibe Coding · Applied AI R&D & Prototyping) + `Partner with AITECH` / `Explore AI Lab` 버튼. EN 기본(필요 시 KO 전환 · KO에서는 `에이아이테크`), 버킹엄궁전 배경(진주빛 반투명 오버레이)
2. **핵심 숫자 · 자격** (`#about`)
3. **대표 강연 · 워크숍 주제** (`#topics`)
4. **함께해 온 기관** (`#orgs`) — 2줄 무한 마퀴(티커): ① 공공·대기업·일본 금융·교육 경력 기관 25개(왼쪽으로 흐름) ② 아시아경제 교육센터 공모전·프로젝트 멘토링 발자취 9개(오른쪽으로 흐름, 더 담백하게). hover 시 정지, `prefers-reduced-motion` 시 정지·가로 스크롤
5. **글로벌 학습 · 협력** (`#global`) — Johns Hopkins University (Whiting School of Engineering) 국제 자격 과정(수료 사실만 텍스트로 표기) + 협력 제안 문구
6. **AI 융합논문 기반 연구 및 구현** (`#research`) — NeoFusion AX 기반 대표 연구·구현 사례 5개 유형(01~05) + 추가 16개 프로젝트 영문 제목 아카이브 마퀴
7. **책과 인사이트** (`#book`)
8. **강연 · 자문 · 협업 문의** (`#contact`) — 문의 문구 원클릭 복사

## KO / EN 전환

기본(첫 방문) 언어는 **English**입니다 (`<html lang="en">`, 정적 본문도 영문). 상단 `EN | KO` 토글을 누르면 전체 문구가 한국어로 전환됩니다. 번역 문구는 `index.html` 안의
`<script type="application/json" id="i18n-data">` 의 `ko` / `en` 키에 모여 있습니다. 선택 언어는 `localStorage`(`aitech-site-lang-v2`)에 저장됩니다.

## 수정 · 재배포

GitHub Pages는 **`gh-pages` 브랜치**(루트)에서 게시됩니다. 내용을 고친 뒤 `main`과 `gh-pages` 두 브랜치에 함께 커밋·푸시하면 GitHub Pages가 자동으로 다시 빌드합니다.

```bash
git add index.html
git commit -m "Update homepage content"
git branch -f gh-pages main
git push origin main gh-pages
```

> 참고: 저장소 **Settings → Pages**에서 Source를 `main` / `(root)`로 바꾸면 `main`만 푸시해도 됩니다.

## 사용자 도메인 연결 (나중에)

현재는 기본 GitHub Pages 주소(`https://sheom5133.github.io/aitech-homepage/`)로 서비스합니다.
나중에 도메인(예: `aibuckingham.com`)을 구매해 연결할 때는:

1. 저장소 루트에 도메인 이름을 적은 `CNAME` 파일 추가 (예: `aibuckingham.com`)
2. 도메인 DNS에서 apex(`@`)는 GitHub Pages A 레코드(`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`)로, `www`는 `sheom5133.github.io`로 CNAME 연결
3. GitHub 저장소 **Settings → Pages → Custom domain** 에서 도메인을 입력하고 **Enforce HTTPS** 활성화

> 참고: 기존 명함 QR의 인물정보 페이지(`sheom5133/eom-profile`)는 별도 저장소로 그대로 유지됩니다.
