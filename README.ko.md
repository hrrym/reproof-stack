# Reproof Stack

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md)

> 필요한 증명은 절대 줄이지 않는다. 같은 증명은 두 번 만들지 않는다.

**Reproof Stack**은 장시간 테스트, 전체 검증, 인수 실행, 독립 감사, 재검증처럼 비용이 큰 증명 작업을 위한 의사결정 규율을 제공하는 Agent Skill입니다.

[pstack-claude](https://github.com/michael-denyer/pstack-claude)에서 영감을 받은 검증 우선(verification-first) 워크플로를 도입하면 에이전트가 추측 대신 실제 증거로 작업을 입증하게 됩니다. 하지만 엄격한 검증을 본격적으로 운영하기 시작하면 곧 **재증명 비용 폭발**이라는 다음 병목에 부딪히게 됩니다. 몇 분짜리 증빙 수정이 5시간짜리 전체 재실행을 유발하거나, 병렬 워커들이 동일한 공통 검증을 반복하는 식입니다.

Reproof Stack은 증명 강도를 약화시키거나 계약 및 권한 경계를 우회하지 않으면서 이 문제를 체계적으로 정리하도록 돕습니다.

## 주요 특징

- **분석과 권한의 엄격한 분리**: 분석 결과만 제시할 뿐, 테스트 생략·증거 재사용·게이트 우회·신선도/독립성 완화에 대한 권한을 부여하지 않습니다. 기술적으로 재사용 가능하더라도 계약이 실행을 요구한다면 `RUN_AS_REQUIRED`로 판단하고 `FOLLOWUP`에 개선 제안을 남깁니다.
- **자주 혼동되는 네 가지 개념 구분**:
  - **Computation reuse(계산 재사용)** — 입력이 동일한 순수 계산을 다시 수행하지 않는 것.
  - **Evidence reuse(증거 재사용)** — 기존에 유효한 산출물을 재생성하지 않고 인용하는 것.
  - **Execution provenance(실행 이력)** — 누가 어떤 입력과 환경에서 실행해 정상 종료했는지의 증명(동일한 바이트나 해시만으로는 독립 실행을 증명하지 못합니다).
  - **Result ingestion(결과 수집)** — 실행 자체와 파서·전송·수집 스크립트 오류를 분리하여 진단하는 것.
- **두 가지 동작 모드**:
  - **런타임 결정**(`RUN` / `SCOPED_RUN` / `REUSE_CANDIDATE` / `RUN_AS_REQUIRED` / `HOLD`): 비용이 큰 검증을 시작하거나 재실행하기 직전에 적용합니다.
  - **설계 시점 점검**(*Before a requirement becomes binding*): 비용이 큰 증명 요구사항을 추가·강화하기 전에 `GOAL_SERVED`, `PROOF_PROPERTY_PRESERVED`, `WHY_NARROWER_PROOF_IS_INSUFFICIENT`, `INVALIDATION_EFFECT`를 확인합니다.
- **Fail-closed 기본 원칙**: 알 수 없는 의존성은 dirty로 간주하며, 계약이 불명확할 때는 생략·범위 축소·재사용 권한이 없는 것으로 처리합니다.
- **가벼운 검사에는 오버헤드 없음**: 분석 비용이 검사 자체보다 큰 빠른 로컬 검사에는 적용하지 않습니다.

## 설치

`reproof-stack`은 의존성이 없는 순수 스킬(`skills/reproof-stack/SKILL.md` + `references/examples.md`)이며, 주요 에이전트 하네스용 네이티브 매니페스트를 함께 제공합니다.

### Agent Skills CLI(크로스 하네스)

```bash
npx skills add hrrym/reproof-stack
```

### Claude Code

```text
/plugin marketplace add hrrym/reproof-stack
/plugin install reproof-stack@reproof-stack
```

### Codex

이 저장소의 `.agents/plugins/marketplace.json` / `.codex-plugin/plugin.json`으로 설치하거나, `skills/reproof-stack/`를 Codex 스킬 디렉터리(`~/.codex/skills/reproof-stack` 또는 `.agents/skills/reproof-stack`)에 복사하세요.

### Antigravity

플러그인(`.antigravity-plugin/plugin.json`)으로 설치하거나, `skills/reproof-stack/`를 워크스페이스의 `.agents/skills/reproof-stack` 또는 전역 스킬 디렉터리에 복사하세요.

### GitHub Copilot / Cursor / 기타 하네스

`skills/reproof-stack/`를 사용 중인 하네스의 스킬 디렉터리(예: `.agents/skills/reproof-stack`, `.cursor/skills/reproof-stack`)에 복사하거나 심볼릭 링크로 연결하세요.

## 저장소 구조

```text
reproof-stack/
├── .agents/plugins/marketplace.json   # Codex 플러그인 마켓플레이스 매니페스트
├── .antigravity-plugin/plugin.json    # Antigravity 플러그인 매니페스트
├── .claude-plugin/
│   ├── marketplace.json               # Claude Code 마켓플레이스 매니페스트
│   └── plugin.json                    # Claude Code 플러그인 매니페스트
├── .codex-plugin/plugin.json          # Codex 플러그인 매니페스트
├── .github/plugin/plugin.json         # GitHub Copilot 플러그인 매니페스트
├── skills/
│   └── reproof-stack/
│       ├── SKILL.md                   # 스킬 본문
│       └── references/
│           └── examples.md            # 일반화된 6가지 실전 사례
├── LICENSE
└── README.md
```

## 감사의 말

[pstack-claude](https://github.com/michael-denyer/pstack-claude)(및 Lauren Tan의 원본 `pstack`)의 검증 우선 워크플로 규율에서 영감을 받았습니다.

## 라이선스

[MIT](LICENSE)
