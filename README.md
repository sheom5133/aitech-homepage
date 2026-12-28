# AITECH — 에이아이테크(AITECH) 글로벌 AI 전환 컨설팅 홈페이지

에이아이테크(AITECH)의 글로벌 부티크 AI 전환(AX) 컨설팅 공식 홈페이지입니다.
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

## 구성 (스크롤 순서 — 글로벌 컨설팅 9단 구조)

1. **Hero** (`#hero`) — 좌측 유리질감 "The Four Promises" 패널(Dignity & Insight · Center & Synthesis · Trust & Dialogue · Approachable & Sharp) + 우측 **AITECH** 회사 역량·역할(AX Strategy & Advisory · Executive & Enterprise AI Education · AI Agents & Vibe Coding · Applied AI R&D & Prototyping) + `Partner with AITECH` / `Explore AI Lab` 버튼. EN 기본(필요 시 KO 전환 · KO에서는 `에이아이테크`), 버킹엄궁전 배경(진주빛 반투명 오버레이)
2. **Why AI Initiatives Stall** (`#challenges`) — 실패 유형 3카드(우선순위 없는 로드맵 · 업체 종속 블랙박스 · 거버넌스 부재) + 흔한 증상 마퀴
3. **Your AI. Your Rules.** (`#governance`) — 딥 네이비 밴드, 거버넌스 3원칙(실행 위치 · 데이터 접근 제한 · 사람의 결정권)
4. **Three Modular Practices** (`#services`) — ① AX Advisory & Governance ② Executive & AI-Native Education ③ Applied AI Lab & Vibe Coding + `3-day diagnostic` 안내
5. **4-Phase Delivery & Tangible Deliverables** (`#process`) — Diagnose · Architect · Build & Pilot · Enable & Evolve 4열 타임라인 + 단계별 산출물
6. **Sectors & Clients We Serve** (`#industries`) — 조직 트랙 3종(Enterprise · Mid-Size & Growth · Public & Education) + 핵심 도메인 4종 + Multi-AI 중립 스택 배지
7. **Proof — Track Record, Global Learning & AI Lab** (`#proof`)
   - **함께해 온 기관** (`#orgs`) — 2줄 무한 마퀴(티커): ① 공공·대기업·일본 금융·교육 경력 기관 25개(왼쪽으로 흐름) ② 아시아경제 교육센터 공모전·프로젝트 멘토링 발자취 9개(오른쪽으로 흐름, 더 담백하게). hover 시 정지, `prefers-reduced-motion` 시 정지·가로 스크롤
   - **글로벌 학습 · 협력** (`#global`) — Johns Hopkins University (Whiting School of Engineering) 국제 자격 과정(수료 사실만 텍스트로 표기) + 협력 제안 문구
   - **AI 융합논문 기반 연구 및 구현** (`#research`) — NeoFusion AX 기반 대표 연구·구현 사례 5개 유형(01~05) + 추가 16개 프로젝트 영문 제목 아카이브 마퀴
   - **책과 인사이트** (`#book`)
8. **Executive FAQ** (`#faq`) — 4개 질문/답변 아코디언
9. **60-Minute Diagnostic CTA + Contact & Office** (`#contact`) — 진단 브리핑 CTA 카드 + 연락처(전화·이메일·사업장 주소·프로필) + 문의 문구 원클릭 복사 → Footer(`© 2026 AITECH · All Rights Reserved`)

상단 내비게이션: `Services` · `Process` · `Industries` · `AI Lab` · `FAQ` · `EN | KO` · **`60-Min Diagnostic`** 버튼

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
