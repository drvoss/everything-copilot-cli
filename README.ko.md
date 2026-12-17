<p align="center">
  <img src="docs/images/copilot.svg" width="80" alt="Copilot CLI" />
</p>

<h1 align="center">everything-copilot-cli</h1>

<p align="center">
  <strong>GitHub Copilot CLI를 위한 Copilot-first 가이드 &amp; 설정 시스템</strong><br/>
  Agents · Skills · Rules · Multi-AI Orchestration
</p>

<p align="center">
  <a href="LICENSE"><img src="docs/images/badge-license.svg" alt="MIT License" /></a>
  <a href="#"><img src="docs/images/badge-copilot-cli-ready.svg" alt="Copilot CLI Ready" /></a>
  <a href="#"><img src="docs/images/badge-models.svg" alt="20+ Models" /></a>
  <a href="#"><img src="docs/images/badge-agents.svg" alt="8 Agents" /></a>
  <a href="#"><img src="docs/images/badge-skills.svg" alt="117 Skills" /></a>
  <a href="https://skills.sh/drvoss/everything-copilot-cli"><img src="https://skills.sh/b/drvoss/everything-copilot-cli" alt="skills.sh installs" /></a>
  <a href="#multi-ai-orchestration-"><img src="docs/images/badge-multi-ai.svg" alt="Multi-AI Orchestrator" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.zh.md">中文</a>
</p>

---

## 이게 뭔가요?

**everything-copilot-cli**는 GitHub 위에서 AI 기반 소프트웨어 개발을 운영하기 위한 Copilot-first 운영 키트입니다.

이 저장소는 세 가지 아이디어를 중심으로 구성됩니다:

- **GitHub를 시스템의 기준점으로** — 이슈, PR, Actions, 코드 검색을 부가 기능이 아니라 핵심 입력이자 출발점으로 삼습니다
- **Copilot CLI를 오케스트레이션 허브로** — 작업을 적절한 모델이나 에이전트로 라우팅하고, 결과를 다시 GitHub 흐름으로 수렴시키는 조율 레이어로 봅니다
- **모델 선택을 라우팅 결정으로** — Copilot 내부에서는 GPT, Claude, Gemini 계열을 작업별로 고르고, 별도 specialist tool이 더 적합할 때는 Codex CLI 같은 외부 도구를 조율합니다

결과적으로 이 저장소는 에이전트, 스킬, 규칙, MCP 설정, 오케스트레이션 패턴을 함께 제공하는 컬렉션이 됩니다. 가능한 곳에서는 portable하게, 핵심 강점이 걸린 곳에서는 Copilot-native하게 설계합니다.

> 이 저장소의 community pattern이 Claude Code, Codex CLI, Cursor CLI, Antigravity CLI (`agy`) 같은 외부 specialist worker를 어떻게 조율하는지는 [Multi-AI Orchestration](#multi-ai-orchestration-) 섹션을 참고하세요.

---

## 설계 원칙

| 원칙 | 실제 의미 |
|------|----------|
| **GitHub를 시스템 기준점으로** | 모든 워크플로우는 GitHub에서 시작하고 끝납니다. 이슈는 task 입력이고, PR은 에이전트 출력이며, Actions는 관찰 계층입니다. |
| **Copilot CLI를 오케스트레이션 허브로** | Copilot은 단순히 코드를 생성하는 도구가 아니라 specialist를 조율하는 허브입니다. Claude는 깊이 추론하고, Codex는 빠르게 생성하며, Cursor는 IDE와 컨텍스트를 공유한 상태로 repo를 편집하고, Antigravity (`agy`)는 멀티모델/멀티모달 분석을 맡습니다. Copilot은 이를 라우팅하고 합성합니다. |
| **모델 선택은 라우팅이지 충성도가 아니다** | 모든 task를 가장 잘 처리하는 단일 모델은 없습니다. 이 저장소의 스킬과 패턴은 각 subtask를 가장 적합한 모델로 라우팅하도록 설계되었습니다. |
| **포터블 코어, Copilot-native 레이어** | 대부분의 스킬은 agentskills.io 호환 런타임 어디서나 작동합니다. Copilot 전용 기능은 `skills/copilot-exclusive/`에 분리되어 있어 native Copilot 의존 여부를 명확히 알 수 있습니다. |

---

## 왜 Copilot CLI인가?

Copilot CLI가 multi-AI 개발 워크플로우의 허브로 강한 이유는 세 가지 역량에 있습니다:

**GitHub-native access** — Copilot CLI는 GitHub MCP 서버를 기본으로 제공합니다. 이슈, PR, Actions 로그, 코드 검색을 스크랩된 텍스트가 아니라 구조화된 도구 호출로 다룹니다. 별도 GitHub 통합 계층이 필요 없습니다.

**멀티모델 라우팅** — 같은 세션 안에서 `/model`이나 에이전트별 override로 GPT, Claude, Gemini 계열을 바꿔 쓸 수 있습니다. 아키텍처에는 고성능 추론 모델, 보일러플레이트에는 빠른 모델, 트리아지에는 저비용 모델을 고르는 식입니다.

**오케스트레이션 프리미티브** — Plan Mode, Autopilot, Fleet, Background Delegation, 내장 SQLite 세션 DB가 복잡한 multi-agent 워크플로우의 빌딩 블록을 제공합니다. 별도 specialist tool이 더 맞는 경우에는 이 저장소의 오케스트레이션 패턴으로 Codex CLI, Claude Code, Cursor CLI, Antigravity CLI (`agy`)에 위임하고 결과를 다시 GitHub로 연결할 수 있습니다.

<details>
<summary>전체 기능 레퍼런스 (11개)</summary>

| # | 장점 | 설명 |
|---|------|------|
| 1 | **GitHub 네이티브 통합** | Issues, PR, Actions, 코드 검색 — 내장 MCP로 별도 설정 없이 바로 사용 |
| 2 | **20개 이상 모델 선택** | GPT-6.x, Claude Sonnet/Opus 5.5, Gemini 4 Hydrogen — 작업별로 최적의 모델 선택 (`/model` 로 현재 목록 확인) |
| 3 | **IDE ↔ CLI 원활한 전환** | VS Code, JetBrains, 터미널에서 동일한 Copilot 컨텍스트 유지 |
| 4 | **Plan Mode** | 구조화된 텍스트 플래닝 — 코드를 작성하기 전에 단계별 구현 계획을 수립 |
| 5 | **Autopilot Mode** | 가드레일이 있는 자율 작업 실행 |
| 6 | **Background Agents** | `&` 또는 `/delegate`로 클라우드 에이전트에 위임, `/resume`으로 재개 |
| 7 | **Fleet Mode** | 병렬 에이전트 실행 — 여러 에이전트가 동시에 작업 분담 |
| 8 | **Session SQL Database** | 세션별 내장 SQLite — 구조화된 데이터, 할일 추적, 상태 관리 |
| 9 | **Cross-Session Memory** | `session_store`로 이전 세션 기록을 검색하고 재사용 |
| 10 | **LSP 퍼스트클래스 지원** | Language Server Protocol 통합으로 정밀한 코드 인텔리전스 |
| 11 | **Multi-AI Orchestrator** | Copilot을 메타 허브로 삼아 Claude Code, Codex, Cursor CLI, Antigravity (`agy`)를 통합 조율 _(community pattern)_ |

</details>

---

## 빠른 시작

다음 플러그인 중 하나를 설치합니다:

```bash
# 이 저장소의 marketplace 추가
copilot plugin marketplace add drvoss/everything-copilot-cli

# 전체 컬렉션 설치 (권장)
copilot plugin install everything-copilot-cli@everything-copilot-cli

# 특정 워크플로만
copilot plugin install copilot-native-workflows@everything-copilot-cli
```

둘 중 하나만 선택하세요. 전체 컬렉션에 특정 워크플로 스킬 9개가 이미 포함되어 있어 둘 다 설치하면 이름이 겹칩니다. 플러그인은 스킬만 설치합니다. 대상 프로젝트에 instructions, rules, contexts, agents까지 심으려면 기존 clone + setup 흐름을 계속 사용하세요:

```bash
# 1. GitHub Copilot CLI 설치
npm install -g @github/copilot

# 2. 저장소 클론
git clone https://github.com/drvoss/everything-copilot-cli.git
cd everything-copilot-cli

# 3. 클론한 저장소 검증
npm install && npm run setup

# 4. 내 프로젝트에 컬렉션 설치
npm run setup -- --target /path/to/your-project
```

첫 번째 명령은 README의 clone + setup 흐름이 정상인지 빠르게 검증합니다. 두 번째 명령도 계속 이 저장소 루트에서 실행하며, `--target`으로 지정한 내 프로젝트 경로에 컬렉션을 설치합니다.

4단계에서는 다음 설치 프로필 중 하나를 고를 수 있습니다:

| 프로필 | 추천 여부 | 설치 내용 |
|---|---|---|
| `minimal` | 가볍게 시작할 때 | `.github/copilot-instructions.md`만 설치 |
| `recommended` | **예** | starter instructions, agents, skills, rules 설치 |
| `full` | 고급 설정용 | contexts 포함 전체 설치 |
| `custom` | 세부 제어가 필요할 때 | 각 구성 요소를 설명과 함께 직접 선택 |

setup는 프로젝트 instructions를 `.github/copilot-instructions.md`에 쓰고, custom agents는 `.github/agents/`에, project skills는 `.github/skills/`에, rules는 `.github/copilot/rules/`에 설치합니다. `full` 프로필은 contexts도 `.github/copilot/contexts/`에 설치합니다.

이 저장소의 `npm run setup` 경로는 지금도 instructions, rules, contexts, agents, skills까지 전체 프로필을 한 번에 설치하는 가장 빠른 방법입니다. 반대로 개별 skill만 추가하거나 제거하고 싶다면 GitHub Copilot CLI v1.0.85+의 `copilot skill` 명령을 사용할 수 있습니다:

```bash
# 로컬 파일에서 이 저장소에 skill 설치
copilot skill add --project ./skills/development/fix-build-errors/SKILL.md

# URL에서 이 저장소에 skill 설치
copilot skill add --project https://example.com/path/to/SKILL.md

# 로컬 디렉터리를 skill 소스로 등록 (복사가 아니라 등록)
copilot skill add ./skills/development/fix-build-errors

# 설치된 skill을 이름으로 제거
copilot skill remove fix-build-errors
```

이 저장소의 instructions, rules, contexts, agents, skills를 함께 설치하려면 `npm run setup`을 사용하세요.
CLI에서 skill을 하나씩 추가/제거하려면 `copilot skill add/remove`를 사용합니다. 파일이나 URL을 주면
`~/.copilot/skills/<이름>/SKILL.md`로, `--project`를 붙이면 프로젝트의 `.github/skills`로 **복사**됩니다.
반면 디렉터리를 주면 복사하지 않고 **skill 소스로 등록**하므로 `--project`가 적용되지 않습니다.
구 형식 `copilot plugins install/remove --skill`과 `--scope` 플래그는 Copilot CLI v1.0.85에서
퇴역했습니다.
v1.0.121부터 `copilot skill remove NAME`은 `copilot skill list`에 보이는 프로젝트 skill도 지웁니다.
`.agents/skills`·`.claude/skills`와 현재 디렉터리의 `.github/skills`에 있는 skill이 여기에 포함됩니다.
여러 소스에 같은 이름이 있으면 지우기 전에 `copilot skill list`에서 경로를 확인하세요.
Copilot은 marketplace 관리와 리소스별 활성화/비활성화도 지원합니다. 자세한 내용은 [plugin 및 marketplace 생명주기 가이드](guides/copilot-exclusive-features.md#plugin-and-marketplace-lifecycle)를 참고하세요.

이제 프로젝트에 설치한 에이전트, 스킬, 규칙과 함께 Copilot CLI를 사용해보세요:

```bash
# 프로젝트 디렉토리에서 세션 시작
cd your-project
copilot
```

`copilot`이 시작되면 다음으로 설치가 정상 인식됐는지 빠르게 확인할 수 있습니다:

```text
- 시작 배너에 프로젝트 custom instruction이 보이고, project skills / agents 수가 함께 표시되어야 합니다.
- `/instructions`를 실행했을 때 설치된 project instructions가 보여야 합니다.
- `/skills`를 실행했을 때 built-in 항목만이 아니라 project skills도 보여야 합니다.
- `/agent`를 실행했을 때 `planner` 같은 custom agent가 보여야 합니다.
- built-in skills만 보이고 project agents가 없다면, 이 저장소의 설치 내용이 아직 현재 프로젝트에서 인식되지 않은 것입니다.
```

```bash
# planner 에이전트 사용 (세션 안에서)
> 사용자 관리 REST API를 설계해줘 — plan mode 사용

# TDD 워크플로우 실행
> TDD로 인증 모듈에 테스트 추가해줘

# 멀티 AI 오케스트레이션
> Claude가 아키텍처 추론, Codex가 구현, Copilot이 리뷰 — 적절히 위임해줘
```

> 자세한 안내는 [빠른 시작 가이드](guides/the-quickstart-guide.md)를 참고하세요.
> 그대로 따라 해보는 쉬운 실습은 [입문자용 스킬 실습 가이드](guides/the-beginner-skills-tutorial.ko.md)를 이용하세요.

### Claude Code에서 스킬 사용하기

이 스킬들은 공개 Agent Skills 형식이라 Claude Code에서도 쓸 수 있습니다.

```bash
claude plugin marketplace add drvoss/everything-copilot-cli
claude plugin install everything-copilot-cli@everything-copilot-cli
```

Claude Code 2.1.311(Windows 11)에서 확인했습니다. 당시 109개 스킬이 모두 설치되어 실행되고, `/everything-copilot-cli:stack-detector` 같은 슬래시 호출과 Claude가 스스로 고르는 자동 호출이 모두 동작합니다. 플러그인 스킬 이름에는 플러그인 접두사가 붙으므로, 전체 컬렉션과 `copilot-native-workflows`를 함께 설치해도 Claude Code에서는 충돌하지 않습니다.

어떤 플러그인을 설치할까요? 전체 컬렉션(`everything-copilot-cli`, 스킬 117개)과 집중 번들(`copilot-native-workflows`, 스킬 9개) 중에서 고르면 됩니다. 둘 다 설치하면 Claude가 직접 고를 때 이름이 같은 스킬은 전체 컬렉션 쪽이 선택됐습니다. 갱신은 `claude plugin update everything-copilot-cli@everything-copilot-cli`를 실행하고 Claude Code를 다시 시작하세요. 두 플러그인 모두 버전은 0.1.1입니다.

알아 두실 점이 두 가지 있습니다.

- **커스텀 에이전트는 Copilot 전용으로 둡니다.** Claude Code 플러그인에는 스킬만 들어 있습니다. 품질 차이가 아니라 형식 차이 때문입니다. 도구마다 에이전트를 정의하는 프런트매터가 다릅니다. 우리 에이전트는 Copilot CLI의 도구(`view`, `grep`, `task`)와 모델을 지정하는데, Claude Code는 자체 도구 이름(`Read`, `Grep`, `Agent`)을 기대하고 도구 목록이 맞지 않는 서브에이전트는 시작하지 않습니다.

  서로 어긋나는 사본 두 벌을 관리하기보다 Copilot CLI에 맞춘 한 벌을 유지하기로 했고, 실행되지 않는 에이전트가 목록에 보이지 않도록 Claude Code 플러그인에서는 뺐습니다. Claude Code용 에이전트 세트를 기여해 주신다면 환영합니다.
- **일부 스킬은 Copilot CLI 기능을 기준으로 쓰여 있습니다.** `copilot-exclusive`의 스킬(Plan Mode, Autopilot, `/delegate`)과 일부 PowerShell 예시는 Copilot CLI 워크플로를 설명합니다. Claude Code에서도 로드되지만 그 부분은 Copilot CLI에서 가장 유용합니다.

### Cursor와 Antigravity에서 스킬 사용하기

두 도구 모두 같은 Agent Skills 형식을 읽습니다. 편한 방법을 고르세요.

```bash
# Cursor Agent CLI 또는 Antigravity CLI — 프로젝트의 .agents/skills에 설치
npx skills add drvoss/everything-copilot-cli --agent cursor
npx skills add drvoss/everything-copilot-cli --agent antigravity-cli

# Antigravity CLI — GitHub에서 네이티브 플러그인으로 설치
agy plugin install https://github.com/drvoss/everything-copilot-cli
```

Cursor Agent CLI 2026.10.22와 Antigravity CLI 1.4.7(Windows 11)에서 확인했습니다. 당시 109개 스킬이 모두 발견되었고 `/conventional-branch` 같은 슬래시 호출이 두 도구에서 동작했습니다. Cursor는 로컬 플러그인 폴더와 `npx skills` 경로로 시험했습니다.

Cursor는 우리 `.claude-plugin/marketplace.json`도 읽습니다. `cursor-agent plugin marketplace add drvoss/everything-copilot-cli`로 마켓플레이스를 등록·인덱싱한 뒤, Cursor 앱의 Customize → Plugins에서 플러그인을 설치합니다(CLI에는 플러그인 설치 명령이 없습니다).

앱에서 설치를 확인했습니다. `copilot-native-workflows`를 설치하면 Customize → Skills에 스킬이 나타나고, `cursor-agent -p "..." --mode=ask --trust`가 `--plugin-dir` 없이 플러그인 캐시에서 `stack-detector`를 로드했습니다. Copilot 형식 에이전트 8개는 로드되지 않습니다(Subagents 탭이 비어 있음). 원격 환경(`/home/ubuntu/.cursor/skills-cursor`)에서 실행된 채팅 한 건에서는 스킬을 쓸 수 없었으므로 로컬 Agent나 CLI를 사용하세요. 플러그인 스킬이 `/` 슬래시 목록에 나타나는지는 검증하지 않았으니 이름으로 요청하세요.

마켓플레이스 등록은 추가한 시점의 커밋에 고정되며, `marketplace update`는 인덱싱 시각만 갱신합니다. 새 커밋을 받으려면 `cursor-agent plugin marketplace remove everything-copilot-cli`를 실행한 뒤 `--git-ref` 없이 `marketplace add drvoss/everything-copilot-cli`를 다시 실행하세요.

어떤 플러그인을 설치할까요? 마켓플레이스에는 전체 컬렉션(스킬 117개)과 집중 번들 `copilot-native-workflows`(스킬 9개)가 있으며, 둘 중 하나를 설치하면 됩니다.

알아 두실 점:

- **에이전트는 로드되지 않습니다.** Claude Code와 마찬가지로 Copilot 형식의 에이전트 8개는 두 도구에서 인식되지 않습니다. 스킬은 정상적으로 설치되어 실행됩니다.
- **Antigravity 헤드리스 모드는 기본적으로 셸 명령을 거부합니다.** `agy -p`에서 "이 프로젝트의 스택을 감지해 줘" 같은 자연어 요청은 PowerShell을 쓰는 스킬에 명령 권한이 필요해 빈 응답이 나올 수 있습니다. 슬래시 호출이나 대화형 실행을 쓰거나 권한을 직접 허용하세요.
- **`copilot-exclusive` 스킬은 Copilot CLI 기능을 설명합니다.** 예를 들어 `plan-mode-mastery`는 Copilot CLI에만 있는 Plan Mode와 SQL todo를 다룹니다.

### 어디서 받을 수 있나요

| 채널 | 명령 또는 링크 | 상태 |
|---|---|---|
| Copilot CLI 마켓플레이스 | `copilot plugin marketplace add drvoss/everything-copilot-cli` | 이용 가능 |
| Claude Code 마켓플레이스 | `claude plugin marketplace add drvoss/everything-copilot-cli` | 이용 가능 (스킬만) |
| Antigravity CLI | `agy plugin install https://github.com/drvoss/everything-copilot-cli` | 이용 가능 |
| Cursor 마켓플레이스 | `cursor-agent plugin marketplace add drvoss/everything-copilot-cli` 후 Customize → Plugins에서 설치 | 등록·앱 설치 확인됨. 로컬 앱과 CLI에서 스킬 로드, 에이전트는 미로드 |
| skills.sh (`npx skills`) | [skills.sh/drvoss/everything-copilot-cli](https://skills.sh/drvoss/everything-copilot-cli) | 등록됨. Cursor, Antigravity 등에 설치 |
| GitHub Release | [v0.1.1](https://github.com/drvoss/everything-copilot-cli/releases/tag/v0.1.1) | 배포됨. `v*` 태그는 보호됨 |

Claude 디렉터리와 awesome-copilot 제출은 아직 하지 않았습니다.

---

## 저장소 구조

```text
everything-copilot-cli/
├── .github/plugin/                # Copilot CLI 마켓플레이스 매니페스트
├── .claude-plugin/                # Claude Code 플러그인 + 마켓플레이스 매니페스트
├── plugins/                       # 생성된 집중 번들 (copilot-native-workflows)
├── agents/                        # 에이전트 정의 (8개 코어 에이전트)
│   ├── planner.md
│   ├── architect.md
│   ├── code-reviewer.md
│   ├── security-reviewer.md
│   ├── tdd-guide.md
│   ├── build-error-resolver.md
│   ├── doc-updater.md
│   └── refactor-cleaner.md
│
├── skills/                        # 재사용 가능한 워크플로우 스킬 (117개)
│   ├── copilot-exclusive/         #   ★ Copilot 전용 스킬 (26개)
│   ├── development/               #   개발 스킬 (30개)
│   ├── documentation/             #   문서화 스킬 (6개)
│   ├── security/                  #   보안 스킬 (13개)
│   ├── testing/                   #   테스팅 스킬 (7개)
│   ├── workflow/                  #   워크플로우 스킬 (27개)
│   ├── product/                   #   프로덕트 스킬 (5개)
│   └── content/                   #   콘텐츠 & GEO 스킬 (3개)
│
├── rules/                         # 코딩 규칙 & 가이드라인
│   ├── common/                    #   범용 규칙 (6개)
│   ├── languages/                 #   언어별 규칙: TS, Python, Go, C#, Java, C++
│   └── frameworks/                #   프레임워크 규칙 (8개)
│
├── orchestration/                 # ★ Multi-AI Orchestration
│   ├── patterns/                  #   11가지 오케스트레이션 패턴
│   ├── configs/                   #   MCP 브릿지 설정
│   ├── skills/                    #   오케스트레이션 스킬 (9개)
│   ├── templates/                 #   재사용 가능한 오케스트레이터 템플릿
│   └── examples/                  #   실전 예제 (6개)
│
├── guides/                        # 종합 가이드 (17개)
├── mcp-configs/                   # MCP 서버 설정 (7개 파일; 설정 6개 + README)
├── examples/                      # 프로젝트별 copilot-instructions 예제
│   ├── nextjs-app/
│   ├── python-api/
│   ├── dotnet-webapp/
│   └── monorepo/
│
├── contexts/                      # 컨텍스트 프리셋
├── references/                    # 체크리스트 & 패턴 레퍼런스 (루트/하위 디렉터리 포함 14개 파일)
│   ├── github-actions-efficiency/ #   Actions 효율성 감사 레퍼런스
│   ├── github-codespaces-efficiency/ # Codespaces 최적화 가이드
│   ├── security-scan/             #   스택별 보안 가이드
│   ├── testing-patterns.md        # AAA 구조, mock 전략, 컴포넌트/API/E2E 패턴
│   ├── security-checklist.md      # OWASP Top 10, 인증, 입력 검증, 보안 헤더
│   ├── performance-checklist.md   # Core Web Vitals, 프론트/백엔드 최적화
│   ├── accessibility-checklist.md # WCAG 2.1 AA, 키보드 내비게이션, 스크린 리더
│   └── ecosystem-monitoring-playbook.md # 모니터링 주기, 프롬프트 유형, adopt/adapt/reject 결정 기준
├── scripts/                       # 셋업 & 마이그레이션 도구
└── tests/                         # 테스트 스위트
```

---

## 핵심 구성 요소

### 에이전트 (8개 코어)

역할, 시스템 프롬프트, 도구 세트가 사전 설정된 에이전트 정의입니다. Copilot CLI의 에이전트 형식에 맞춰 작성되어 있습니다. Claude Code 플러그인에 스킬만 들어 있는 이유는 [Claude Code에서 스킬 사용하기](#claude-code에서-스킬-사용하기)를 참고하세요.

| 에이전트 | 역할 |
|----------|------|
| **planner** | 작업을 의존성 추적이 포함된 구조화된 계획으로 분해 |
| **architect** | 시스템 아키텍처와 컴포넌트 경계를 설계 |
| **code-reviewer** | 버그, 로직 오류, 보안 이슈에 대한 코드 리뷰 |
| **security-reviewer** | OWASP/CWE 분류 기반의 집중 보안 감사 |
| **tdd-guide** | Test-Driven Development 워크플로우 — red/green/refactor |
| **build-error-resolver** | 빌드/컴파일 에러 진단 및 수정 |
| **doc-updater** | 코드 변경에 맞춰 문서를 동기화 |
| **refactor-cleaner** | 안전한 리팩토링 기회를 식별하고 실행 |

### 스킬 (총 117개 · 8개 카테고리)

에이전트가 호출할 수 있는 재사용 가능하고 조합 가능한 워크플로우입니다. 모두 [agentskills.io](https://agentskills.io) 스펙을 따릅니다.

<details>
<summary><strong>★ Copilot 전용 스킬 (26개)</strong></summary>

GitHub Copilot CLI 고유 기능을 활용하는 스킬입니다:

| 스킬 | 설명 |
|------|------|
| `context-prime` | 세션 시작 시 README, 파일 트리, 커밋, 스택 로딩 |
| `session-management` | 내장 SQLite로 할일 추적 및 구조화된 상태 관리 |
| `plan-mode-mastery` | 승인 워크플로우가 포함된 구조화된 텍스트 플래닝 |
| `autopilot-patterns` | 가드레일이 있는 자율 실행 |
| `background-agent` | `&` / `/delegate`로 클라우드 에이전트에 위임 |
| `fleet-parallel` | `/fleet`으로 병렬 에이전트 실행 |
| `github-code-search` | GitHub 전체 코드 검색을 활용해 실제 구현 예시를 찾고 컨텍스트로 주입 |
| `github-pr-workflow` | PR 워크플로 — 내장 GitHub MCP로 읽고 `/pr`·`gh`로 생성·병합 |
| `github-issue-triage` | 이슈 대량 분류 및 트리아지 |
| `github-codespaces-efficiency` | GitHub Codespaces의 시작 시간, 머신 크기, prebuild 범위, 비용을 점검하고 필요한 개발 도구는 유지한 채 최적화 |
| `actions-debugging` | 네이티브 Actions 접근으로 CI 실패 디버깅 |
| `cross-session-memory` | 이전 세션 컨텍스트를 검색하고 재개 |
| `copilot-memory` | CLI, 클라우드 에이전트, 코드 리뷰가 공유하는 저장소 수준 Copilot 메모리를 검토하고 정리 |
| `knowledge-curator` | 반복되는 교훈을 영구적인 프로젝트 가이드로 승격 |
| `mcp-builder` | 새 MCP 서버를 설계하고 구현한 뒤 검증, 리로드, 테스트까지 수행 |
| `multi-model-strategy` | 작업별 최적 모델 선택 |
| `mcp-ecosystem` | 커스텀 MCP 서버로 기능 확장 |
| `ide-switching` | VS Code ↔ CLI 원활한 컨텍스트 공유 |
| `scope-guard` | 작업을 좁은 쓰기 범위에 고정하고 위험한 변경 전 명시적 중단 규칙 추가 |
| `team-planner` | SQL 로스터 + `/fleet` 디스패치로 전문가 팀 구성 |
| `agentic-engineering` | 15분 단위 작업 설계, eval-first 루프, 명시적 I/O 계약 |
| `stack-detector` | 프로젝트 기술 스택 감지 후 컬렉션 내 관련 스킬·룰셋 추천 |
| `task-intake-router` | 들어온 작업을 적절한 모드, agent type, 모델, 위임 경로로 라우팅 |
| `ecosystem-intake` | 큐레이션된 생태계 소스를 adopt/adapt/reject 백로그 후보로 변환 |
| `sub-agent-sandboxing` | 위임 작업에 루프 감지, 서킷 브레이커, 샌드박스 승격 규칙을 걸어 결과 수용 전 런타임 안전장치를 추가 |
| `token-cost-optimizer` | 대규모 Copilot 작업 전에 모델, 컨텍스트, 병렬성으로 인한 비용 상승을 선제적으로 줄임 |

</details>

<details>
<summary><strong>개발 스킬 (30개)</strong></summary>

| 스킬 | 설명 |
|------|------|
| `api-and-interface-design` | 공개 API/CLI/webhook/SDK 계약을 구현 전에 먼저 정의 |
| `design-reference-extraction` | 레퍼런스 페이지를 실측해(스크린샷에서 읽은 값은 추정으로 표시) 디자인 토큰으로 정리하고, 검증용 샘플 페이지로 재측정해 확인한 뒤 `DESIGN.md`로 기록 |
| `design-to-code` | Figma 프레임·스크린샷·핸드오프를 기존 토큰과 컴포넌트로 실제 UI 로 구현하고 브레이크포인트마다 시안과 대조 |
| `go-runtime-debugging` | Go 의 panic·hang·deadlock·goroutine/메모리 누수·data race 를 -race·goroutine 덤프·pprof·trace·Delve 로 진단 |
| `kubernetes-maintenance-preflight` | Kubernetes 노드 drain 전 읽기 전용 사전 점검: 파드 분류, PodDisruptionBudget 허용치, 다른 노드의 ready 엔드포인트, go/no-go 기록 |
| `tdd-workflow` | Red → Green → Refactor 사이클 |
| `code-review` | 심각도 수준이 포함된 구조화된 코드 리뷰 |
| `cpp-debugging` | C++ 오류가 객체 수명, 정의되지 않은 동작, 네이티브 크래시, 디버거에서만 드러나는 상태를 포함할 때 심볼, sanitizer, 플랫폼별 디버거로 증상을 패치하기 전에 원인을 추적 |
| `fix-github-issue` | 이슈 읽기 → 버그 위치 → 수정 → 테스트 → PR |
| `implement` | PRD·스펙·이슈를 5단계(TDD → 타입체크 → 전체 suite → /review → commit) 루프로 커밋까지 연결 |
| `fix-build-errors` | 빌드 실패 진단 및 해결 |
| `improve-codebase-architecture` | 코드베이스가 바꾸기, 테스트하기, 탐색하기 어렵게 느껴질 때 아키텍처 마찰을 드러내고 더 깊은 모듈 후보 하나를 구체적 리팩터링 방향까지 좁힘 |
| `performance-optimization` | 측정 기반으로 병목을 찾고 성능 개선을 검증 |
| `pr-multi-perspective-review` | 6가지 관점 PR 리뷰: PM/Dev/QA/Security/DevOps/UX |
| `review` | 고정된 git 기준점 대비 변경사항을 저장소 규약과 원본 스펙 두 축으로 분리 검토 |
| `receiving-code-review` | 리뷰 피드백을 코드베이스에 대해 검증하고, 형식적 동의 대신 기술적 근거로 반박 |
| `prototype` | 설계 질문이 아직 흐릴 때 하나의 질문에 답하는 로직/UI 폐기형 프로토타입을 빠르게 만들고, 이후 삭제하거나 흡수하도록 유도 |
| `refactor-clean` | 동작 보존하며 데드 코드 제거 및 로직 단순화 |
| `diagnose` | 가장 빠른 피드백 루프를 먼저 만들고, 가설 우선순위를 매긴 뒤 필요한 계측만 추가 |
| `source-driven-development` | 공식 문서를 먼저 검증한 뒤 구현하는 소스 우선 개발 |
| `spec-driven-development` | 코드 작성 전 기술 스펙 작성 — 인터페이스와 경계를 먼저 확정 |
| `context-engineering` | AI 에이전트 태스크를 위한 컨텍스트 최적화 — 노이즈 최소화, 시그널 극대화 |
| `deprecation-and-migration` | 3단계 프로세스로 구 API를 안전하게 제거하고 새 패턴으로 마이그레이션 |
| `skill-creator` | 워크플로우 설명에서 새 SKILL.md 초안 생성 |
| `systematic-debugging` | 재현 → 격리 → 가설 → 검증의 4단계 디버깅 |
| `terraform-safe-workflow` | Terraform/OpenTofu 를 안전하게 변경: 검증, 저장한 plan 검토, 그 plan 만 apply, 재 plan 무변경 확인, moved/import 로 복구 |
| `zoom-out` | 로컬 코드 디테일에서 한 단계 추상화 수준을 올려 소유 모듈, 호출자, 도메인 의미를 다시 맵핑 |

**콤보 스킬** (두 기술을 함께 사용할 때 활성화):

| 스킬 | 설명 |
|------|------|
| `nextjs-prisma` | Next.js App Router + Prisma 프로젝트의 타입 안전 데이터 페칭 및 Server Actions |
| `react-vitest` | React + Vitest 프로젝트의 컴포넌트 테스트 설정 및 패턴 |
| `nestjs-prisma` | NestJS + Prisma의 PrismaService 싱글톤, 레포지토리 패턴 및 단위 테스트 |

</details>

<details>
<summary><strong>문서화 스킬 (6개)</strong></summary>

| 스킬 | 설명 |
|------|------|
| `add-to-changelog` | Keep a Changelog 형식, semver 버전 동기화 |
| `doc-update` | 구현 변경 시 문서 동기화 |
| `document-generate` | 기능, 모듈, 프로젝트용 Diataxis 문서를 소스에서 신규 생성 |
| `api-documentation` | 소스 코드에서 API 문서 생성 및 유지 |
| `code-tour` | 코드베이스 온보딩용 VS Code CodeTour `.tour` 파일 생성 |
| `architecture-decisions` | 되돌리기 어려운 기술적 결정을 ADR로 문서화 |

</details>

<details>
<summary><strong>보안 스킬 (13개)</strong></summary>

| 스킬 | 설명 |
|------|------|
| `agent-owasp-check` | AI 에이전트 시스템을 OWASP Top 10 for Agentic Applications 기준으로 점검 |
| `agent-governance` | AI 에이전트 시스템에 정책 제어, 승인 게이트, 신뢰 점수, append-only 감사 추적을 추가 |
| `agent-supply-chain` | 에이전트 플러그인과 MCP 번들의 무결성 매니페스트를 검증하고 변조 탐지 및 승격 게이트를 적용 |
| `container-hardening` | Dockerfile·OCI 이미지 강화: digest 고정 베이스, 멀티스테이지, non-root 실행, 레이어에 시크릿 금지, 이미지 스캔, 최소 권한 기동 확인 |
| `evaluate-repository` | AI 에이전트 거버넌스를 포함한 7개 차원 1~10점 보안 스코어카드 + 개선 계획 |
| `gha-security-review` | GitHub Actions 워크플로우에서 pwn request, 표현식 주입, 자격 증명 상승 같은 CI/CD 공격 경로를 검토 |
| `security-scan` | OWASP Top 10 + 의존성 감사 |
| `secret-detection` | 소스 및 git 히스토리에서 하드코딩된 시크릿 탐지 |
| `input-validation` | SQL/XSS/CSRF 인젝션 공격 방어 |
| `security-bounty-hunter` | 버그 바운티 관점 취약점 탐색 및 개념 증명 |
| `pr-security-review` | 인증, 인젝션, 시크릿, OWASP Top 10 중심의 PR 보안 분석 |
| `threat-model-analyst` | 신뢰 경계, abuse case, 변경 중심 발견을 포함한 STRIDE-A 위협 모델을 구축하거나 갱신 |
| `mcp-implementation-security-review` | MCP server/client 구현의 소스코드를 인증, 세션, 레이트리밋, 스키마 검증, SDK 사용 관점으로 리뷰하고 파일/라인 인용 발견을 작성 |

</details>

<details>
<summary><strong>워크플로우 스킬 (27개)</strong></summary>

| 스킬 | 설명 |
|------|------|
| `commit-workflow` | 컨벤셔널 커밋 + 이모지, 원자적 분할 가이드 |
| `conventional-branch` | 병렬 작업 전에 Git 브랜치 이름을 컨벤셔널 타입/설명 형식으로 생성하거나 검증 |
| `doubt-driven-development` | 비사소한 결정을 굳히기 전에 fresh-context 적대적 리뷰로 검증 |
| `incident-response` | 운영 장애 대응: 심각도와 역할 지정, 단일 타임라인, 완화 우선, 정기 상황 공지, 담당자가 있는 비난 없는 회고 |
| `release` | 태그 → GitHub Release → 배포 (npm/PyPI/Docker) |
| `finishing-a-development-branch` | 테스트 검증 후 워크트리 상태를 감지하고 merge/PR/유지/폐기 옵션을 제시·실행 |
| `verification-before-completion` | 완료 주장 전에 새 명령 출력으로 작업 완료를 증명 |
| `sprint-workflow` | 전체 스프린트: 구상 → 계획 → 구축 → 리뷰 → 테스트 → 출시 → 모니터링 |
| `deployment-canary` | 출시 후 카나리 점검, 롤백 기준, promote/hold 판단 |
| `security-audit` | OWASP Top 10 + STRIDE 위협 모델링 |
| `sprint-retro` | git 메트릭을 활용한 데이터 기반 회고 |
| `cost-audit` | AI 토큰 비용 감사 및 모델/프롬프트 최적화 권고 |
| `github-actions-efficiency` | GitHub Actions 워크플로우의 CI minutes, 캐시, concurrency, 트리거 범위, 낭비 실행을 감사 |
| `council` | 고위험 의사결정을 위한 네 가지 관점 적대적 토론 패널 |
| `deep-research` | 체계적 멀티소스 리서치 및 구조화 합성 |
| `grill-me` | 계획의 숨은 가정, 의존성, 위험이 드러날 때까지 한 번에 한 질문씩 압박 검증 |
| `grill-with-docs` | 기존 문서, 용어집, ADR과 대조하며 구현 전 계획을 압박 검증 |
| `handoff` | 기존 아티팩트를 중복하지 않고 다음 세션, 에이전트, 머신을 위한 인계 문서 생성 |
| `implementation-review` | 구현 결과 diff를 원래 작업 지시와 대조해 수정 지시가 가능한 피드백을 작성 |
| `interview-me` | 계획, 스펙, 코드를 쓰기 전에 사용자가 실제로 원하는 것을 먼저 발굴 |
| `llm-wiki` | 리서치나 도메인 지식이 세션마다 반복될 때 GitHub나 커밋된 프로젝트 가이드를 대체하지 않는 보조 마크다운 위키로 합성 지식을 누적 |
| `outside-voice` | 구현 전·중·후에 challenge/consult/review 모드로 독립적인 세컨드 오피니언을 받음 |
| `prompt-optimizer` | 거친 프롬프트 초안을 플레이스홀더 없는 완성형 채팅 프롬프트로 재작성 |
| `to-issues` | 계획, 스펙, PRD를 검증 가능한 얇은 수직 슬라이스 이슈들로 분해 |
| `triage` | 단일 이슈에 구조화된 트리아지가 필요할 때 분류, 재현, 추가 정보 요청, 후속 에이전트/종결 메모까지 이슈 트래커에 남김 |
| `using-git-worktrees` | 저장소를 다시 클론하지 않고 병렬 브랜치 작업용 별도 작업 디렉터리 생성 |
| `wayfinder` | 한 세션으로 끝내기엔 너무 크거나 모호한 작업을 위해, breadth-first triage와 명시적 Deferred 섹션, 구현 전 confirmation gate를 갖춘 destination-centric 계획을 수립 |

</details>

<details>
<summary><strong>프로덕트 스킬 (5개)</strong></summary>

| 스킬 | 설명 |
|------|------|
| `create-prd` | Jobs-to-be-Done 기반 PRD 템플릿 |
| `feature-prioritization` | 임팩트 × 신뢰도 × 노력 매트릭스 |
| `opportunity-solution-tree` | Teresa Torres의 OST 프레임워크 |
| `launch-strategy` | Alpha → Beta → GA 런치 체크리스트 |
| `product-capability` | 요구사항을 AC 및 추적 행렬이 포함된 SRS 스타일 명세로 변환 |

</details>

<details>
<summary><strong>테스팅 스킬 (7개)</strong></summary>

| 스킬 | 설명 |
|------|------|
| `fuzz-testing` | 파서·디코더를 생태계 기본 퍼저로 커버리지 유도 퍼징하고, 시간 제한 CI 실행과 최소화한 크래시 회귀 테스트로 마무리 |
| `test-coverage` | 커버리지 갭 식별 및 타겟 테스트 작성 |
| `e2e-testing` | 핵심 사용자 경로 E2E 테스트 스캐폴딩 |
| `eval-harness` | SQL 추적 테스트 케이스로 LLM 파이프라인 평가 스위트 구축 |
| `qa-review` | 테스트 피라미드 균형, 테스트 품질, 신뢰성, CI 결함 보고 체계를 QA 관점에서 리뷰 |
| `browser-devtools` | 브라우저 DevTools로 런타임 DOM, 네트워크, 성능 검증 |
| `ux-audit` | Krug 계열 휴리스틱으로 사용성을 점검하고 우선순위 이슈를 정리 |

</details>

<details>
<summary><strong>콘텐츠 스킬 (3개)</strong></summary>

| 스킬 | 설명 |
|------|------|
| `ai-visibility` | GEO 최적화: llms.txt, AI 크롤러 접근 최적화 |
| `content-strategy` | 키워드 리서치, 토픽 클러스터, 콘텐츠 캘린더 |
| `seo` | 기술적 SEO 감사: Core Web Vitals, 구조화 데이터, 크롤링 이슈 |

</details>

### 규칙

범위별로 정리된 코딩 규칙과 가이드라인입니다:

- **Common Rules** — 범용 모범 사례 (에러 처리, 로깅, 네이밍 컨벤션)
- **Language-Specific Rules** — TypeScript, Python, Go, C#, Java, C++
- **Framework-Specific Rules** — Next.js, React, Vue, Prisma, Playwright, NestJS, Cloudflare Workers, Vitest

### 오케스트레이션

Multi-AI Orchestration 시스템 (아래 [전용 섹션](#multi-ai-orchestration-) 참고).

---

## 가이드

| 가이드 | 설명 |
|--------|------|
| **빠른 시작** | 5분 안에 시작하기 |
| **숏폼 가이드** | 일상적 사용을 위한 간결한 레퍼런스 |
| **롱폼 가이드** | 모든 기능에 대한 심층 안내 |
| **보안 가이드** | 보안 모범 사례 및 스캐닝 |
| **Copilot 전용 기능** | Copilot CLI에서만 가능한 기능 |
| **Copilot vs Claude Code** | 두 도구의 강점, 한계, 함께 쓰는 방법 비교 |
| **Claude Code에서 마이그레이션** | 개념 매핑이 포함된 단계별 전환 가이드 |
| **Gemini CLI에서 마이그레이션** | Gemini CLI 워크플로를 Antigravity CLI (`agy`)로 이전 |
| **Native Hooks + GitHub Actions** | Copilot 세션 내 훅을 Git Hooks / Actions / Prompt Guards로 보완 |
| **오케스트레이션 가이드** | Multi-AI 오케스트레이션 패턴 및 설정 |
| **스킬 작성 모범 사례** | 실제로 동작하는 트리거 우선 description 작성법 |
| **스킬 테스팅 가이드** | 프롬프트웨어의 트리거 정확도 및 출력 품질을 테스트하며, Promptfoo는 선택적 출력 품질 보조 도구로 활용 |
| **QA 에이전트 가이드** | 경계면 교차 비교 기반의 실질적인 QA 에이전트 설계 |
| **입문자용 스킬 실습 가이드 (EN)** | 일반 프롬프트와 스킬 기반 프롬프트 차이를 체감하는 복붙 실습 |
| **입문자용 스킬 실습 가이드 (KO)** | 한국어 버전 입문자 실습 가이드 |
| **입문자용 스킬 실습 가이드 (JA)** | 일본어 버전 입문자 실습 가이드 |
| **입문자용 스킬 실습 가이드 (ZH)** | 중국어 버전 입문자 실습 가이드 |

모든 가이드는 [`guides/`](guides/) 디렉토리에 있습니다.

---

## Multi-AI Orchestration ★

> **두 레이어 — 구분이 중요합니다.**
>
> **Copilot-native**: GitHub MCP, `/model` 전환, Plan Mode, Autopilot, Fleet, Background Agents, Session SQL database는 Copilot CLI에 내장된 기능입니다.
>
> **Community pattern**: Claude Code, Codex CLI, Cursor CLI, Antigravity CLI (`agy`)와의 크로스-툴 오케스트레이션은 이 저장소가 shell/MCP/pipeline 기반 워크플로 패턴으로 문서화한 것입니다. 외부 CLI 설치에 의존하며 Copilot의 공식 내장 기능은 아닙니다.

### 핵심 아이디어

모든 일을 가장 잘하는 단일 AI는 없습니다. Claude는 추론에, Codex는 빠른 구현에, Cursor는 repo-aware 멀티 파일 편집에, Antigravity (`agy`)는 멀티모델/멀티모달 분석에, Copilot은 GitHub 통합에 강합니다. 이 모든 것을 **한 곳에서** 쓸 수 있다면 어떨까요?

```text
┌─────────────────────────────────────────────────────────────────┐
│                       GitHub Copilot CLI                        │
│                   (Orchestrator / 메타 허브)                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐ │
│  │Claude Code │  │ Codex CLI  │  │ Cursor CLI │  │Antigravity │ │
│  │   (추론)   │  │   (구현)   │  │(Repo 편집) │  │ (agy·멀티  │ │
│  │            │  │            │  │            │  │ 모델/비전) │ │
│  └────────────┘  └────────────┘  └────────────┘  └────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5가지 크로스-AI 오케스트레이션 패턴

| 패턴 | 동작 방식 | 적합한 상황 |
|------|-----------|-------------|
| **Shell Invocation** | Copilot이 셸 명령으로 다른 CLI를 호출 | 단순한 작업 위임 |
| **MCP Bridge** | Model Context Protocol 서버를 통해 에이전트 연결 | 구조화된 도구 공유 |
| **Message IPC** | 파일/파이프를 통한 프로세스 간 통신 | 실시간 협업 |
| **Pipeline** | 에이전트를 순차 연결 — 이전 출력이 다음 입력으로 | 다단계 워크플로우 |
| **Agent Council** | 여러 에이전트가 토론하고 결정에 투표 | 중요한 의사결정 |

### 6가지 팀 내부 오케스트레이션 패턴 (Patterns 6–11)

| 패턴 | 동작 방식 | 적합한 상황 |
|------|-----------|-------------|
| **Fan-Out Parallel** | 독립 서브태스크 동시 병렬 디스패치 | 배치 작업 |
| **Producer-Reviewer** | 반복적 제작→리뷰 피드백 루프 | 아티팩트 품질 개선 |
| **Hierarchical Delegation** | 중첩 오케스트레이터 (루트→도메인→전문가) | 대규모 멀티도메인 작업 |
| **Iterative Refinement** | 측정 가능한 종료 기준 기반 자기 개선 루프 | 품질 민감한 생성 |
| **Review Trio** | PR 외 아티팩트 (RFC, 스키마, 아키텍처) 3자 리뷰 | 배포 전 검토 |
| **Sub-Agent Sandboxing** | 워크트리·범위·권한 경계로 위임 에이전트를 격리 | 안전성이 중요한 위임 |

### 도구별 전문 영역

오케스트레이션 생태계의 각 AI 도구는 고유한 전문 영역을 가집니다. Copilot CLI는 이들을 하나로 연결하는 조율자 역할을 합니다:

| AI 도구 | 전문 영역 | 워크플로우에서의 역할 |
|--------|----------|----------------------|
| **Copilot CLI** | GitHub 통합 · 멀티 모델 유연성 · 오케스트레이션 | 메타 허브 / 조율자 |
| **Claude Code** | 심층 추론 · 대규모 컨텍스트 분석 | 추론 전문가 |
| **Codex CLI** | 빠른 코드 생성 · 보일러플레이트 | 구현 전문가 |
| **Cursor CLI** | Repo-aware 멀티 파일 편집 · IDE 공유 컨텍스트 · headless JSON/CI | Repo-aware 에디터 |
| **Antigravity CLI (`agy`)** | 멀티모델 백엔드 (Gemini 3.x/Claude/GPT-OSS) · 멀티모달 · Google grounding · background subagents | 멀티모델 / 멀티모달 specialist |

### 참고 프레임워크

오케스트레이션 시스템은 실전 검증된 멀티 에이전트 프레임워크들을 참고합니다:

- [microsoft/autogen](https://github.com/microsoft/autogen) — Microsoft AutoGen 프레임워크
- [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) — CrewAI 역할 기반 에이전트
- [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) — LangGraph 상태 머신
- [geekan/MetaGPT](https://github.com/geekan/MetaGPT) — MetaGPT 멀티 에이전트 SOP
- [openai/swarm](https://github.com/openai/swarm) — OpenAI Swarm 패턴

> 구현 세부 사항은 [오케스트레이션 가이드](guides/the-orchestration-guide.md)를 참고하세요.

---

## Copilot CLI의 고유 강점

Copilot CLI는 GitHub 워크플로우를 중심으로 설계된 도구입니다. 기본 제공되는 기능들은 다음과 같습니다:

| 기능 | 설명 |
|-----|------|
| **GitHub 네이티브 MCP** | Issues, PR, Actions, 코드 검색 — 별도 설정 없이 바로 사용 |
| **20개 이상 모델 선택** | 작업별로 GPT-6.x, Claude Sonnet/Opus 5.5, Gemini 4 Hydrogen 전환 |
| **IDE ↔ CLI 컨텍스트 공유** | VS Code, JetBrains, 터미널 간 원활한 전환 |
| **Plan Mode** | 코드 작성 전 승인 워크플로우를 포함한 구조화된 텍스트 플래닝 |
| **Autopilot Mode** | 가드레일이 있는 자율 작업 실행 |
| **Background Agents** | `&` / `/delegate`로 클라우드 에이전트에 위임, `/resume`으로 재개 |
| **Fleet Mode** | 병렬 에이전트 실행 — 여러 에이전트가 동시에 작업 분담 |
| **Session SQL Database** | 세션별 내장 SQLite — 구조화된 상태 관리 및 할일 추적 |
| **Cross-Session Memory** | `session_store`와 `/resume`으로 이전 세션 기록 검색 및 재사용 |
| **LSP 통합** | 심볼 인식 기반의 정밀한 코드 인텔리전스 |
| **Multi-AI Orchestration** | 단일 허브에서 Claude Code, Codex, Cursor CLI, Antigravity (`agy`) 통합 조율 _(community pattern)_ |

> 각 기능에 대한 심층 안내는 [Copilot 전용 기능 가이드](guides/copilot-exclusive-features.md)를 참고하세요.

---

## 다른 도구에서 마이그레이션

다른 AI 코딩 도구를 사용하고 계신가요? 스킬 형식이 거의 동일하므로 마이그레이션은 간단합니다:

```text
CLAUDE.md 규칙         →  .github/copilot-instructions.md
.claude/commands/      →  .github/skills/
.claude/settings.json  →  mcp-configs/ & contexts/
Claude Code Hooks      →  Native Copilot Hooks + Git Hooks / GitHub Actions / Prompt Guards
```

마이그레이션 스크립트가 대부분의 작업을 자동화합니다:

```bash
node scripts/migrate-from-claude.js /path/to/your/project
```

> [마이그레이션 가이드](guides/migration-from-claude-code.md)와 [Hooks 가이드](guides/hooks-to-github-actions.md)를 참고하세요.

---

## 기여하기

기여를 환영합니다! 다음과 같은 방법으로 참여할 수 있습니다:

1. **에이전트 추가** — `agents/`에 새로운 에이전트 역할 정의
2. **스킬 생성** — `skills/`에 재사용 가능한 워크플로우 구축
3. **규칙 작성** — `rules/`에 코딩 가이드라인 추가
4. **오케스트레이션 패턴 공유** — `orchestration/`에 기여
5. **가이드 개선** — `guides/`의 문서 보강
6. **예제 추가** — `examples/`에 실전 설정 공유

### 개발 환경

```bash
# 의존성 설치
npm install

# 설정 검증
npm run validate

# 테스트 실행
npm test

# 마크다운 린트
npm run lint:md
```

PR을 제출하기 전에 기존 가이드를 읽고 확립된 패턴을 따라주세요.

---

## 라이선스

[MIT](LICENSE) © Everything Copilot CLI Contributors

---

<p align="center">
  <sub>GitHub Copilot CLI 커뮤니티를 위해 만들어졌습니다</sub>
</p>

<p align="center">
  <sub><a href="https://github.com/affaan-m/everything-claude-code">everything-claude-code</a>와 <a href="https://github.com/hesreallyhim/awesome-claude-code">awesome-claude-code</a>의 선구적인 작업에 감사드립니다</sub>
</p>
