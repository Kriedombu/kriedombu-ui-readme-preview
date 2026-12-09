# kriedombu-ui

**디자인 규칙을 정해 두는 데서 끝나지 않고, 코드로 지키게 하는 React 디자인 시스템입니다.**

[![gate](https://github.com/Kriedombu/kriedombu-ui/actions/workflows/gate.yml/badge.svg)](https://github.com/Kriedombu/kriedombu-ui/actions/workflows/gate.yml)
[![버전 v0.6.1](https://img.shields.io/badge/version-v0.6.1-2f6feb)](https://github.com/Kriedombu/kriedombu-ui-readme-preview/releases)
[![라이선스 MIT](https://img.shields.io/badge/license-MIT-3fa34d)](./LICENSE)

[![접근성 WCAG 2.2 AA 목표](https://img.shields.io/badge/WCAG%202.2-AA%20%EB%AA%A9%ED%91%9C-6f42c1)](./docs/support.md#접근성)
[![React 19 · Next 16 · HeroUI 3 · Tailwind 4](https://img.shields.io/badge/React%2019%20%C2%B7%20Next%2016-HeroUI%203%20%C2%B7%20Tailwind%204-087ea4?logo=react&logoColor=white)](./docs/getting-started.md#요구-환경)
[![시험한 브라우저 엔진 chromium · firefox · webkit](https://img.shields.io/badge/tested-chromium%20%C2%B7%20firefox%20%C2%B7%20webkit-2d7d9a)](./docs/support.md#브라우저)
[![디자인 토큰 DTCG 2025.10](https://img.shields.io/badge/tokens-DTCG%202025.10-e36209)](./docs/api.md#진입점)
[![AI 에이전트 지원 — 매니페스트 · 조립 린트 · 훅](https://img.shields.io/badge/AI%20%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EB%A7%A4%EB%8B%88%ED%8E%98%EC%8A%A4%ED%8A%B8%20%C2%B7%20%EB%A6%B0%ED%8A%B8%20%C2%B7%20%ED%9B%85-cc785c?logo=claude&logoColor=white)](./docs/ai-agents.md)

웹(사용자가 보는 화면)과 어드민(관리자가 보는 화면)이 함께 쓰는 컴포넌트, 페이지 틀, 토큰을 담은 패키지입니다.
규칙을 문서에만 두지 않고 조립 린트, 렌더 검사, Claude Code 훅으로 지키게 합니다.
사람이 조립하든 AI 에이전트가 조립하든 같은 규칙 안에서 화면이 만들어집니다.

- **화면은 고르기만 합니다.** 화면이 정하는 것은 색, 밀도, 배치뿐입니다. 컴포넌트 모양을 덮으면 린트가 막습니다.
- **페이지는 틀에서 시작합니다.** 셸 틀 3개와 페이지 틀 7개가 영역을 정해 두고, 앱은 데이터만 넣습니다.
- **에이전트도 같은 규칙을 읽습니다.** 컴포넌트 매니페스트와 틀마다의 정답 예 페이지가 패키지에 함께 실립니다.

## 문서

- [소개](./docs/intro.md) — 설계 원칙, 시스템 구성, 규모, 이 문서의 낱말
- [시작하기](./docs/getting-started.md) — 요구 환경, 설치, 앱 설정
- [컴포넌트 조립](./docs/composition.md) — 간격, 카드 그리드, 칸 나눔
- [템플릿 선택](./docs/templates.md) — 셸 틀과 페이지 틀 10개
- [테마](./docs/theming.md) — 내 테마, 스코프, UI 문구
- [린트와 검사](./docs/checks.md) — 조립 린트, 조립 검사, 렌더 검사
- [AI 에이전트](./docs/ai-agents.md) — 매니페스트, 황금 페이지, Claude Code 훅
- [API](./docs/api.md) — 진입점, 보조 이름, 명령
- [지원 범위](./docs/support.md) — 접근성, 브라우저, 버전 약속
- [변경 기록](./CHANGELOG.md)
- [이 레포에서 개발](./docs/development.md)

## 빠른 시작

패키지는 비공개 GitHub 레포의 버전 태그에서 받습니다. 그 레포를 읽을 수 있는 GitHub 계정이 필요합니다.

```bash
pnpm add kriedombu-ui@github:Kriedombu/kriedombu-ui#v0.6.1
```

피어 의존성, PostCSS, 앱 CSS, 루트 레이아웃까지 붙이는 전체 순서는 [시작하기](./docs/getting-started.md)에 있습니다.
설정을 마치면 컴포넌트를 부릅니다.

```tsx
import { Button, Field, FormFrame } from "kriedombu-ui"

<FormFrame aria-label="거래처" onSubmit={save} actions={<Button type="submit">저장</Button>}>
  <Field label="상호" name="company" isRequired />
</FormFrame>
```

화면 하나를 통째로 세울 때는 [템플릿 선택](./docs/templates.md)에서 틀을 고르고, 그 틀의 황금 페이지(정답 예)에서 시작합니다.

## 라이선스

[MIT](./LICENSE)
