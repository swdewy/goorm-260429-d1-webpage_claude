# NextAI Studio — Landing Page

AI 에이전트 기반 앱 개발 에이전시 **NextAI Studio**의 소개용 싱글페이지 웹사이트입니다.

---

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 브랜드 | NextAI Studio |
| 핵심 가치 | AI 에이전트를 이용한 현대적 애플리케이션 빌드 |
| 타겟 | 바이브코딩 입문자 ~ 엔터프라이즈 팀 |
| 제작 도구 | Claude AI (claude-sonnet-4-6) |
| 제작일 | 2026-04-29 |

---

## 기술 스택

- **HTML5** — 시맨틱 마크업
- **CSS3** — CSS Variables, Grid, Flexbox, 애니메이션
- **Vanilla JavaScript** — IntersectionObserver, 리플 효과
- 외부 라이브러리 **없음** (zero-dependency)

---

## 페이지 구성

콘텐츠 구조는 [cursor.com/product](https://cursor.com/product)를 참고하였습니다.

```
index.html
├── Navigation      고정 상단바 (blur 배경, 섹션 하이라이트)
├── Hero            메인 타이포 + 핵심 지표 4종
├── Features        핵심 기능 6종 카드 그리드
├── Workflow        4단계 개발 프로세스
├── Showcase        벤토 레이아웃 (코드 뷰어 · 에이전트 상태 · 성과 지표)
├── Testimonials    고객 후기 3종
├── Pricing         요금제 3종 (Starter · Pro · Enterprise)
├── CTA Banner      행동 유도 섹션
└── Footer          4단 컬럼 + 소셜 링크
```

---

## 디자인 시스템

Claude 메인 테마를 기반으로 합니다.

| 역할 | 값 |
|------|----|
| 배경 | `#0E0E10` |
| 카드 배경 | `#1C1C21` |
| 주 강조색 | `#CC785C` (테라코타) |
| 보조 강조색 | `#D4A96A` (앰버) |
| 본문 텍스트 | `#F0EDE8` |
| 보조 텍스트 | `#8B8A8E` |
| 폰트 | Inter, system-ui |

---

## 주요 구현 사항

- **Scroll Reveal** — `IntersectionObserver`로 섹션 진입 시 fadeUp 애니메이션
- **Active Nav** — 현재 뷰포트 섹션에 따라 네비게이션 링크 자동 하이라이트
- **Ripple Effect** — 버튼 클릭 시 물결 효과
- **Gradient Text** — 주요 헤드라인에 CSS gradient 텍스트 적용
- **Bento Grid** — 쇼케이스 섹션 비대칭 카드 레이아웃
- **Responsive** — 모바일(640px), 태블릿(900px) 브레이크포인트 대응

---

## 로컬 실행

별도 빌드 과정이 없습니다. `index.html`을 브라우저에서 바로 열면 됩니다.

```bash
# 로컬 서버로 실행 (선택 사항)
npx serve .
# 또는
python3 -m http.server 8080
```

---

## 파일 구조

```
.
└── index.html    # 전체 페이지 (HTML + CSS + JS 통합)
```

---

## 스크린샷 미리보기

> 브라우저에서 `index.html`을 열어 확인하세요.

**섹션 구성**
- 히어로 — 대형 헤드라인 + 통계 수치
- 기능 그리드 — 6종 카드
- 워크플로우 — 4단계 스텝 인디케이터
- 벤토 쇼케이스 — 코드 뷰어 · 에이전트 플로우 · KPI
- 요금제 — 3종 플랜 (추천 플랜 강조)

---

## 라이선스

MIT
