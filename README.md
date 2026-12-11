# Agent Office Demo

AI 에이전트 팀(**수집 · 초안 · CTO · CSO · COO**)이 협업하고 검수·반려 루프를 돌며 작업하는 과정을 실시간 모션그래픽으로 시각화하는 **무빌드(No-Build) 경량 HTML 샘플 3종**입니다.

- **라이브 데모 (GitHub Pages)**: https://ggplab.github.io/agent-office-demo/
- **라이선스**: MIT (코드·그래픽 모두 자체 제작, 유튜브·강의·상업적 활용 가능)

## 포함된 스타일 샘플 3종

| 파일 | 스타일 | 특징 |
|---|---|---|
| [`index.html`](./index.html) | 샘플 선택 갤러리 | 3가지 스타일을 한 화면에서 비교하고 열 수 있는 런처 |
| [`01-isometric-dark-studio.html`](./01-isometric-dark-studio.html) | 2D 아이소메트릭 다크 스튜디오 | 60fps Canvas 아이소메트릭 오피스, 패킷 이동, WebSocket 브리지 UI |
| [`02-pixel-art-retro.html`](./02-pixel-art-retro.html) | 16비트 도트 픽셀아트 오피스 | 코드 기반 오리지널 픽셀 스프라이트, `.jsonl` 스타일 터미널 로그 |
| [`03-editorial-newsroom-warm.html`](./03-editorial-newsroom-warm.html) | 웜페이퍼 에디토리얼 뉴스룸 | 밝은 편집국 데스크 플로우, 임원 검수 체크리스트, 원고 버전 추적 |

## 바로 실행하기

빌드 도구 없이 저장소를 클론하거나 파일을 내려받아 `.html` 파일을 브라우저에서 열면 바로 동작합니다.

```bash
git clone https://github.com/ggplab/agent-office-demo.git
open agent-office-demo/index.html
```

## 실제 에이전트(Claude Code / n8n 등) 연동 인터페이스

3개 샘플 모두 브라우저 전역에 `window.AgentOffice.emit(event)` 함수를 제공합니다.

```js
window.AgentOffice.emit({
  agent: "cto",              // researcher | writer | cto | cso | coo
  state: "reviewing",        // idle | walking | working | reviewing | approved | rejected
  bubble: "자동화 스크립트 검수 중...",
  log: "[CTO] 코드 및 외부 API 연결 검증 시작"
});
```

## 참고 오픈소스 생태계

실제 Claude Code 세션 파일(`.jsonl`)을 그대로 시각화하려면 아래 오픈소스와 함께 활용할 수 있습니다.

- [pablodelucca/pixel-agents](https://github.com/pablodelucca/pixel-agents) (MIT) — Claude Code 트랜스크립트 비침습 감시 (`npx pixel-agents`)
- [paulrobello/claude-office](https://github.com/paulrobello/claude-office) (MIT) — Claude Code Hooks + PixiJS + FastAPI 기반 시각화
- [ringhyacinth/Star-Office-UI](https://github.com/ringhyacinth/Star-Office-UI) (코드 MIT / 기본 아트 에셋 비상업 라이선스 주의) — HTTP `/set_state` 기반 오피스 대시보드
