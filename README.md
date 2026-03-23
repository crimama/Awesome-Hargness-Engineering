# Awesome Harness Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> LLM Coding Agent를 제어하고 성능을 극대화하기 위한 Harness Engineering 리소스 총망라

AI 코딩 에이전트(Claude Code, Codex CLI, Gemini CLI, OpenCode 등)의 Skills, MCP Servers, Agents, Plugins, Hooks, Multiplexers, Rules 등을 포괄적으로 정리한 리스트입니다.

## 호환성 태그

| 태그 | 설명 |
|------|------|
| `CC` | Claude Code |
| `CX` | OpenAI Codex CLI |
| `GC` | Gemini CLI |
| `OC` | OpenCode |
| `AD` | Aider |
| `GS` | Goose |
| `AP` | Amp (Sourcegraph) |
| `CP` | GitHub Copilot CLI |
| `MCP` | Any MCP Client |
| `ALL` | 대부분의 CLI 에이전트와 호환 |

---

## 목차

- [CLI Coding Agents](#cli-coding-agents)
- [IDE & Editor Plugins](#ide--editor-plugins)
- [Agent Multiplexers & Parallel Dev](#agent-multiplexers--parallel-dev)
- [Agent Orchestrators](#agent-orchestrators)
- [Skills & Skill Toolkits](#skills--skill-toolkits)
- [MCP Servers](#mcp-servers)
- [Hooks](#hooks)
- [Plugins](#plugins)
- [Memory & Context](#memory--context)
- [Rules & Configuration](#rules--configuration)
- [CLAUDE.md & Agent Config Templates](#claudemd--agent-config-templates)
- [Terminal & Ghostty](#terminal--ghostty)
- [Workflow Automation](#workflow-automation)
- [Security & Sandboxing](#security--sandboxing)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Harness Engineering Frameworks](#harness-engineering-frameworks)
- [Autonomous Agent Platforms](#autonomous-agent-platforms)
- [Orchestration Frameworks](#orchestration-frameworks)
- [Code Review Tools (CLI)](#code-review-tools-cli)
- [Marketplaces & Directories](#marketplaces--directories)
- [Awesome Lists](#awesome-lists)

---

## CLI Coding Agents

주요 터미널 기반 AI 코딩 에이전트

| Name | Description | LLM Support |
|------|-------------|-------------|
| [Claude Code](https://github.com/anthropics/claude-code) | Anthropic의 공식 CLI 코딩 에이전트. Skills, Hooks, Subagents, MCP, Plugins 지원 | Claude |
| [Codex CLI](https://github.com/openai/codex) | OpenAI의 Rust 기반 경량 코딩 에이전트. AGENTS.md, MCP, 플러그인 지원 | OpenAI |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Google의 오픈소스 터미널 AI 에이전트. Extensions 프레임워크 내장 | Gemini |
| [OpenCode](https://github.com/opencode-ai/opencode) | Go 기반 오픈소스 TUI 코딩 에이전트. 75+ 프로바이더, LSP, MCP 지원 | 75+ providers |
| [Aider](https://github.com/Aider-AI/aider) | AI 페어 프로그래밍 CLI. Git 네이티브, 100+ 언어, 음성 코딩 지원 | Most LLMs |
| [Goose](https://github.com/block/goose) | Block의 오픈소스 확장형 AI 에이전트 (Rust). MCP 기반, 25+ 프로바이더 | 25+ providers |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | GitHub 터미널 에이전트. Plan/Autopilot 모드, MCP 서버, 플러그인 시스템 | Multiple |
| [Amp](https://ampcode.com/) | Sourcegraph의 코딩 에이전트 (CLI + VS Code). Deep 모드, MCP, 무제한 토큰 | Multiple |
| [Droid (Factory)](https://github.com/Factory-AI/factory) | 엔터프라이즈 터미널 에이전트. Terminal-Bench 1위 (58.75%) | Model-agnostic |
| [Kilo Code](https://github.com/Kilo-Org/kilocode) | Cline/Roo fork. Architect/Coder/Debugger 모드, MCP 마켓플레이스. 500+ 모델 | 500+ models |
| [OpenClaw](https://github.com/openclaw/openclaw) | Self-hosted 에이전트 런타임. 50+ 통합, 100+ 커뮤니티 스킬 | Multiple |
| [Open Codex](https://github.com/codingmoh/open-codex) | 완전 오픈소스 Codex CLI 대안. 로컬 모델 지원 | Local LLMs |
| [Roo Code](https://github.com/RooCodeInc/Roo-Code) | Cline fork. AI 페르소나 모드, 멀티 모델 지원, 22K+ stars | Multiple |
| [Continue](https://github.com/continuedev/continue) | 오픈소스 AI 코드 어시스턴트 CLI. CI에서 소스 제어 가능한 AI 체크 | Multiple |
| [Pi](https://github.com/pi-mono) | 미니멀 터미널 코딩 하네스. 통합 LLM API, TUI, Skills, MCP | Multiple |

## IDE & Editor Plugins

| Name | Description | Platform |
|------|-------------|----------|
| [Cline](https://github.com/cline/cline) | VS Code 자율 코딩 에이전트. 파일 편집, 터미널, 브라우저, MCP 지원 | VS Code |
| [Cursor](https://cursor.com) | AI-first 코드 에디터 (VS Code fork). Agent 모드, Rules 시스템 | Standalone |
| [Windsurf](https://windsurf.com) | AI IDE. Cascade 에이전트, Global/Project Rules, Memories 시스템 | Standalone |
| [Zed AI](https://zed.dev) | Rust 기반 에디터. Agentic 편집, Agent Client Protocol (ACP) | Standalone |
| [Augment Code](https://www.augmentcode.com) | AI 코딩 어시스턴트. 200K 토큰 Context Engine | VS Code, JetBrains, CLI |
| [Obsidian Copilot](https://github.com/logancyang/obsidian-copilot) | Obsidian AI 어시스턴트. 채팅, Vault QA, 에이전트 모드. 100K+ 사용자 | Obsidian |
| [Aidermacs](https://github.com/MatthewZMD/aidermacs) | Emacs에서 Aider를 이용한 AI 페어 프로그래밍 | Emacs |
| [Ghostty Claude (JetBrains)](https://plugins.jetbrains.com/plugin/30166-ghostty-claude) | Ghostty 터미널에서 Claude Code 실행. 에디터 컨텍스트 전달 | JetBrains |

## Agent Multiplexers & Parallel Dev

병렬 AI 에이전트 실행 및 관리 도구

| Name | Description | 호환성 |
|------|-------------|--------|
| [cmux (manaflow)](https://github.com/manaflow-ai/cmux) | libghostty 기반 macOS 터미널. 탭, 분할 창, 소켓 API | `CC` `CX` `GC` `OC` `AD` `GS` `AP` |
| [cmux (craigsc)](https://github.com/craigsc/cmux) | "tmux for Claude Code". Bash 기반 git worktree 라이프사이클 관리 | `CC` |
| [Claude Squad](https://github.com/smtg-ai/claude-squad) | tmux + git worktrees로 멀티 AI 에이전트 관리 | `CC` `CX` `OC` `AP` `AD` |
| [amux](https://github.com/mixpeek/amux) | tmux 기반 병렬 에이전트 멀티플렉서. 웹 대시보드, SQLite 칸반 | `CC` `CX` `ALL` |
| [mux (Coder)](https://github.com/coder/mux) | 격리된 병렬 에이전트 개발 데스크탑 앱 | `CC` `CX` |
| [parallel-code](https://github.com/johannesjo/parallel-code) | 데스크탑 앱: 각 AI 에이전트별 자체 git worktree | `CC` `CX` `GC` |
| [cmux-windows](https://github.com/mkurman/cmux-windows) | Windows 터미널. Claude Code와 Codex용 | `CC` `CX` |
| [NTM](https://github.com/Dicklesworthstone/ntm) | Named Tmux Manager. 브로드캐스트, 충돌 감지, TUI 대시보드 | `CC` `CX` `GC` |
| [Codeman](https://github.com/Ark0N/Codeman) | Claude Code & OpenCode tmux 관리. WebUI, 20 병렬 세션 | `CC` `OC` |
| [agtx](https://github.com/fynnfluegge/agtx) | 멀티 세션 AI 코딩 터미널 관리자 | `CC` `CX` `GC` `OC` |
| [Claude Code Agent Farm](https://github.com/Dicklesworthstone/claude_code_agent_farm) | 20+ Claude Code 에이전트 오케스트레이션. 락 기반 조율 | `CC` |
| [workmux](https://github.com/raine/workmux) | git worktrees + tmux windows 제로 마찰 병렬 개발 | `ALL` |

## Agent Orchestrators

멀티 에이전트 작업 분배 및 조율

| Name | Description | 호환성 |
|------|-------------|--------|
| [Agent Orchestrator (ComposioHQ)](https://github.com/ComposioHQ/agent-orchestrator) | 작업 계획, 병렬 에이전트 스폰, CI 수정, 머지 충돌 해결 | `CC` `CX` `AD` `OC` |
| [claude-code-swarm](https://github.com/rekpero/claude-code-swarm) | 24/7 GitHub 감시, 이슈 디스패치, PR 생성, CI 피드백 루프 | `CC` |
| [ccswarm](https://github.com/nwiizo/ccswarm) | Git worktree 격리 멀티 에이전트 오케스트레이션 | `CC` |
| [ruflo](https://github.com/ruvnet/ruflo) | 에이전트 오케스트레이션 플랫폼. 멀티 에이전트 스웜, RAG 통합 | `ALL` |
| [claude-octopus](https://github.com/nyldn/claude-octopus) | 7개 프로바이더 멀티 AI 오케스트레이션. 47 커맨드, 50 스킬 | `CC` `CX` `GC` |
| [Conductor (Melty Labs)](https://www.conductor.build/) | macOS: Claude Code/Codex worktree 오케스트레이션 + Linear/GitHub 통합 | `CC` `CX` |
| [Superset](https://github.com/superset-sh/superset) | AI 에이전트 시대의 IDE. 격리된 git worktree 에이전트 군단 | `CC` `CX` `ALL` |
| [Emdash](https://github.com/generalaction/emdash) | 오픈소스 Agentic Development Environment (YC W26) | `ALL` |
| [1code](https://github.com/21st-dev/1code) | 코딩 에이전트용 오케스트레이션 레이어 | `CC` `CX` |
| [Code Conductor](https://github.com/ryanmac/code-conductor) | 병렬 Claude Code 서브 에이전트. GitHub 네이티브 오케스트레이션 | `CC` |
| [Conductor OSS](https://conductross.com/) | Markdown 네이티브 AI 에이전트 오케스트레이터. tmux + worktree | `CC` `CX` `GC` `AP` `OC` |

## Skills & Skill Toolkits

| Name | Description | 호환성 |
|------|-------------|--------|
| [SkillKit](https://github.com/rohitg00/skillkit) | 재사용 가능한 스킬 생성 오픈 툴킷. 400K+ 마켓플레이스 스킬 | `CC` `CX` `ALL` |
| [Claude Code Skill Factory](https://github.com/alirezarezvani/claude-code-skill-factory) | 프로덕션 레디 Claude Skills, 에이전트, 슬래시 커맨드 빌딩 툴킷 | `CC` |
| [Tresor](https://gist.github.com/alirezarezvani/a0f6e0a984d4a4adc4842bbe124c5935) | 8개 자율 스킬 (code-reviewer, test-generator 등), 8 전문 에이전트 | `CC` |
| [claude-code-plugins-plus-skills](https://github.com/jeremylongshore/claude-code-plugins-plus-skills) | 340 플러그인 + 1,367 에이전트 스킬. CCPI 패키지 매니저 | `CC` |
| [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | 100+ 전문 Claude Code 서브에이전트 컬렉션 | `CC` |
| [awesome-skills](https://github.com/gmh5225/awesome-skills) | Claude Code, Codex, Gemini CLI, GitHub Copilot 에이전트 스킬 | `CC` `CX` `GC` `CP` |
| [antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) | 1,304+ 에이전틱 스킬 | `CC` `CX` `GC` |
| [marketingskills](https://github.com/coreyhaines31/marketingskills) | 마케팅 스킬: CRO, 카피라이팅, SEO, 분석 | `CC` |

## MCP Servers

### Awesome MCP Lists

| Name | Description |
|------|-------------|
| [awesome-mcp-servers (punkpeye)](https://github.com/punkpeye/awesome-mcp-servers) | 대규모 MCP 서버 큐레이션 |
| [awesome-mcp-servers (wong2)](https://github.com/wong2/awesome-mcp-servers) | MCP 서버 큐레이티드 리스트 |
| [awesome-mcp-servers (appcypher)](https://github.com/appcypher/awesome-mcp-servers) | MCP 서버 큐레이티드 리스트 |
| [best-of-mcp-servers](https://github.com/tolkonepiu/best-of-mcp-servers) | 주간 업데이트 MCP 서버 랭킹 |
| [mcp-awesome.com](https://mcp-awesome.com/) | 1,200+ 품질 검증 MCP 서버 디렉토리 |
| [MCP.so](https://mcp.so) | 3,000+ MCP 서버 인덱스 |
| [Smithery](https://smithery.ai) | 2,200+ MCP 서버 리스팅 |
| [mcpservers.org](https://mcpservers.org) | 종합 MCP 서버 디렉토리 |

### Official & Popular MCP Servers

| Name | Description | 호환성 |
|------|-------------|--------|
| [Official MCP Servers](https://github.com/modelcontextprotocol/servers) | Filesystem, GitHub, Postgres, Slack, Git, Memory, Fetch, Sequential Thinking | `MCP` |
| [filesystem-mcp-server](https://github.com/cyanheads/filesystem-mcp-server) | 크로스 플랫폼 파일 기능. 고급 검색/대체, 트리 탐색 | `MCP` |
| [Desktop Commander](https://desktopcommander.app/) | 터미널 명령 실행 및 데스크탑 제어 via MCP | `CC` `MCP` |
| [Enhanced MCP Memory](https://github.com/cbunting99/enhanced-mcp-memory) | 시맨틱 검색, 지식 그래프 기반 지능형 메모리/작업 관리 | `MCP` |
| [Sequential Thinking Tools](https://github.com/spences10/mcp-sequentialthinking-tools) | 각 추론 단계에서 도구 사용 가이드 | `MCP` |
| [CodeRabbit MCP](https://github.com/bradthebeeble/coderabbitai-mcp) | CodeRabbit AI 리뷰와 GitHub PR 상호작용 | `MCP` |
| [OpenCode MCP Server](https://github.com/nosolosoft/opencode-mcp) | OpenCode CLI 통합용 MCP 서버 | `OC` `MCP` |

### MCP 호환 도구

| Tool | MCP Support |
|------|-------------|
| Claude Code | Built-in, `claude mcp add` |
| Codex CLI | `codex mcp add <server>` |
| Gemini CLI | Extensions 프레임워크 통합 |
| OpenCode | 로컬/리모트 MCP 서버 지원 |
| Goose | MCP 기반 아키텍처 |
| Kilo Code | MCP 마켓플레이스 |

## Hooks

| Name | Description | 호환성 |
|------|-------------|--------|
| [claude-code-hooks](https://github.com/karanb192/claude-code-hooks) | Claude Code 훅 컬렉션. 복사, 붙여넣기, 커스터마이즈 | `CC` |
| [claude-format-hook](https://github.com/ryanlewis/claude-format-hook) | Claude 편집 시 자동 포맷. Biome, Ruff, Prettier 지원 | `CC` |
| [cc-tools](https://github.com/anthropics/cc-tools) | Go 고성능 훅/유틸리티: 스마트 린팅, 테스팅, 스테이터스라인 | `CC` |

**Claude Code Hook 이벤트 (12종)**: PreToolUse, PostToolUse, Notification, Stop, UserPromptSubmit, SessionStart 등
**핸들러 타입**: Command (셸 스크립트), Prompt (시맨틱 평가), Agent (도구 접근 가능한 딥 분석)

## Plugins

| Name | Description | 호환성 |
|------|-------------|--------|
| [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Anthropic 관리 공식 Claude Code 플러그인 디렉토리 | `CC` |
| [claude-mem](https://github.com/thedotmack/claude-mem) | 세션 활동 자동 캡처, AI 압축, 미래 세션에 컨텍스트 주입 | `CC` |
| [claude-code-plugins-plus-skills](https://github.com/jeremylongshore/claude-code-plugins-plus-skills) | 340 플러그인 + 1,367 에이전트 스킬 | `CC` |

## Memory & Context

| Name | Description | 호환성 |
|------|-------------|--------|
| [claude-mem](https://github.com/thedotmack/claude-mem) | 세션 자동 캡처 → AI 압축 → 미래 세션 주입 | `CC` |
| [memory-graph](https://github.com/memory-graph/memory-graph) | 그래프 DB 기반 MCP 메모리 서버. 관계 추적 | `MCP` |
| [mcp-knowledge-graph](https://github.com/shaneholloman/mcp-knowledge-graph) | 로컬 지식 그래프를 통한 영구 메모리 | `MCP` |
| [Enhanced MCP Memory](https://github.com/cbunting99/enhanced-mcp-memory) | 시맨틱 검색, 지식 그래프 기반 지능형 메모리 | `MCP` |
| [Sequential Thinking MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking) | 분기 및 추론 체인 내보내기가 가능한 구조화된 사고 세션 | `MCP` |

**내장 컨텍스트 시스템**:
- `CLAUDE.md` — Claude Code 프로젝트 컨텍스트
- `AGENTS.md` — Codex CLI 에이전트 설정
- `GEMINI.md` — Gemini CLI 컨텍스트
- Aider Repo Map — 함수 시그니처 및 파일 구조 매핑

## Rules & Configuration

IDE 및 에이전트 Rule 파일 관리

| Name | Description | 호환성 |
|------|-------------|--------|
| [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | .cursorrules 파일 큐레이션 | Cursor |
| [awesome-cursor-rules](https://github.com/blefnk/awesome-cursor-rules) | Cursor, Windsurf, VS Code Copilot 최적화 룰 | Cursor, Windsurf, Copilot |
| [awesome-cursor-rules-mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc) | .mdc 포맷 Cursor Rules | Cursor |
| [windsurfrules](https://github.com/kinopeee/windsurfrules) | Windsurf 룰 컬렉션 | Windsurf |
| [ai-prompts](https://github.com/instructa/ai-prompts) | Cursor, Cline, Windsurf, GitHub Copilot용 AI 프롬프트 | Multiple |
| [rules_template](https://github.com/Bhartendu-Kumar/rules_template) | CLINE/RooCode/Cursor/Windsurf 룰 템플릿. 메모리, 추론 포함 | Multiple |
| [awesome-clinerules](https://github.com/JhonMA82/awesome-clinerules) | .cursorrules / Cline 룰 파일 | Cursor, Cline |
| [codex-settings](https://github.com/feiskyer/codex-settings) | Codex CLI 설정, 스킬, 프롬프트 | `CX` |
| [cursorrules.org](https://cursorrules.org) | Cursor 룰 커뮤니티 사이트 | Cursor |
| [Windsurf Rules Directory](https://windsurf.com/editor/directory) | 공식 Windsurf 룰 디렉토리 | Windsurf |

## CLAUDE.md & Agent Config Templates

| Name | Description | 호환성 |
|------|-------------|--------|
| [claude-md-templates](https://github.com/abhishekray07/claude-md-templates) | 다양한 기술 스택용 CLAUDE.md 베스트 프랙티스 & 템플릿 | `CC` |
| [claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 포괄적인 CLAUDE.md 베스트 프랙티스 | `CC` |
| [claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) | 초보→파워유저 가이드. 프로덕션 레디 템플릿, 치트시트 | `CC` |
| [claude-code-tips](https://github.com/ykdojo/claude-code-tips) | 45개 팁. 커스텀 스테이터스라인, 시스템 프롬프트 최적화 등 | `CC` |
| [claude-code-showcase](https://github.com/ChrisWiles/claude-code-showcase) | 훅, 스킬, 에이전트, 커맨드, GitHub Actions 예제 프로젝트 | `CC` |

## Terminal & Ghostty

| Name | Description | 호환성 |
|------|-------------|--------|
| [Ghostty](https://github.com/ghostty-org/ghostty) | GPU 가속, 크로스 플랫폼 터미널 에뮬레이터. 네이티브 UI | `ALL` |
| [Ghostling](https://github.com/ghostty-org/ghostling) | libghostty C API 기반 최소 터미널 에뮬레이터 (레퍼런스) | N/A |
| [cmux (manaflow)](https://github.com/manaflow-ai/cmux) | libghostty 기반 macOS 터미널. AI 코딩 에이전트 특화 | `CC` `CX` `GC` `OC` `AD` |
| [libghostty-aci](https://mcpmarket.com/tools/skills/ghostty-terminal-aci-integration) | libghostty ↔ MCP 서버 & ASGI 웹앱 브릿지 | `CC` `MCP` |
| [Warp](https://warp.dev) | AI 지원 블록 기반 터미널. 팀 협업 | `ALL` |

## Workflow Automation

| Name | Description | 호환성 |
|------|-------------|--------|
| [claude-code-workflows](https://github.com/shinpr/claude-code-workflows) | 전문 AI 에이전트 기반 프로덕션 레디 개발 워크플로우 | `CC` |
| [Claude-Code-Workflow](https://github.com/catlog22/Claude-Code-Workflow) | JSON 기반 멀티 에이전트 프레임워크. Gemini/Qwen/Codex CLI 오케스트레이션 | `CC` `CX` `GC` |
| Claude Code Agent Teams | 네이티브: 팀 리더 + 팀메이트로 멀티 인스턴스 조율 | `CC` |
| Custom Slash Commands | `.claude/commands/*.md` 재사용 가능한 프롬프트 템플릿 | `CC` |

## Security & Sandboxing

| Name | Description | 호환성 |
|------|-------------|--------|
| [claude-code-devcontainer](https://github.com/trailofbits/claude-code-devcontainer) | Trail of Bits의 샌드박스 devcontainer. 바이패스 모드 안전 실행 | `CC` |
| [Docker Sandboxes](https://www.docker.com/blog/docker-sandboxes-run-claude-code-and-other-coding-agents-unsupervised-but-safely/) | Docker microVM에서 코딩 에이전트 격리 실행 | `CC` `CX` `ALL` |

## Benchmarks & Evaluation

| Name | Description |
|------|-------------|
| [SWE-bench Verified](https://www.swebench.com/) | 500개 실제 GitHub 이슈. 업계 표준 벤치마크 |
| [SWE-bench Live](https://swe-bench-live.github.io/) | 라이브 리더보드 |
| [SWE-bench Pro](https://labs.scale.com/leaderboard/swe_bench_pro_public) | Scale Labs 변형 |
| [Terminal-Bench](https://factory.ai/news/terminal-bench) | 샌드박스 CLI 환경에서 멀티 스텝 워크플로우 평가 |
| DPAI Arena (JetBrains) | 언어/프레임워크별 코딩 에이전트 벤치마킹 플랫폼 |
| Cline Bench | 현실적 레포 기반 개발 환경 에이전트 평가 |

## Harness Engineering Frameworks

| Name | Description | 호환성 |
|------|-------------|--------|
| [Harness-Kit](https://github.com/deepklarity/harness-kit) | AI 에이전트 빌딩 킷: 디버깅, 리뷰, 문서, 디지털 트윈 | `CC` `CX` `GC` |
| [agent-harness](https://github.com/MattMagg/agent-harness) | AI 코딩 워크플로우 문서: 원칙, 체크리스트, 불변량 | `ALL` |
| [Agentic Coding Flywheel Setup](https://github.com/Dicklesworthstone/agentic_coding_flywheel_setup) | Ubuntu VPS → 완전한 멀티 에이전트 AI 개발 환경 30분 부트스트랩 | `CC` `CX` `GC` |
| [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 프롬프트 엔지니어링, 컨텍스트 엔지니어링, RAG, AI 에이전트 가이드 | `ALL` |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 모든 소프트웨어를 에이전트 네이티브로 만들기 | `ALL` |

## Autonomous Agent Platforms

| Name | Description |
|------|-------------|
| [Devin](https://devin.ai) | 최초의 자율 AI 소프트웨어 엔지니어. E2E 개발 라이프사이클 |
| [Dify](https://github.com/langgenius/dify) | 로우코드 AI 에이전트 & RAG 워크플로우 플랫폼. 129K+ stars |

## Orchestration Frameworks

범용 멀티 에이전트 오케스트레이션 프레임워크

| Name | Description | 호환성 |
|------|-------------|--------|
| [LangGraph](https://www.langchain.com/langgraph) | 그래프 기반 에이전트 런타임 & 오케스트레이션 | Model-agnostic |
| [CrewAI](https://github.com/crewAI) | 역할 기반 AI 에이전트 오케스트레이션. 46K+ stars | Model-agnostic |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | 멀티 에이전트 프레임워크. "First AI Software Company" | Model-agnostic |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 멀티 에이전트 워크플로우. 트레이싱, 가드레일. 19K+ stars | OpenAI |
| [Google ADK](https://cloud.google.com/agent-development-kit) | Google 에이전트 개발 킷. 17.8K stars | Gemini |
| [Deep Agents (LangChain)](https://github.com/langchain-ai/deepagents) | 계획 도구, 파일시스템 백엔드, 서브에이전트 스폰 | Model-agnostic |
| [Smolagents](https://github.com/huggingface/smolagents) | HuggingFace 경량 에이전트 프레임워크 | Model-agnostic |
| [Flowise](https://github.com/FlowiseAI) | LangChain/LlamaIndex 비주얼 에이전트 빌더 | Model-agnostic |
| [Langflow](https://github.com/langflow-ai) | 드래그앤드롭 AI 워크플로우 빌더 | Model-agnostic |
| Microsoft Agent Framework | Semantic Kernel + AutoGen 멀티 에이전트 SDK | Model-agnostic |

## Code Review Tools (CLI)

| Name | Description | 호환성 |
|------|-------------|--------|
| [CodeRabbit CLI](https://www.coderabbit.ai/cli) | 터미널 기반 코드 리뷰. AST 분석, MCP 클라이언트/서버 | `CC` `CX` `MCP` |
| [Qodo](https://www.qodo.ai/) | 터미널 기반 리뷰 자동화. 15+ 에이전틱 워크플로우 | Multiple |

## Gemini CLI Extensions

| Name | Description |
|------|-------------|
| [Gemini CLI Extensions (GitHub)](https://github.com/gemini-cli-extensions) | 40+ 레포지토리의 확장 기능 |
| Figma Extension | 디자인 → 코드 통합 |
| Security Extension | 코드 변경/PR 취약점 스캐닝 |
| Conductor Extension | 기능 명세, 계획, 구현 |
| Genkit Extension | Genkit 프레임워크로 AI 앱 빌딩 |
| Data Commons Extension | 공개 데이터셋 자연어 쿼리 |
| GWS (Google Workspace) | Workspace API 디스커버리 + 내장 MCP 서버 |
| Maestro | 12개 전문 서브에이전트 멀티 에이전트 플랫폼 |

## Marketplaces & Directories

| Name | Description |
|------|-------------|
| [SkillsMP](https://skillsmp.com/) | Claude, Codex, ChatGPT 에이전트 스킬 마켓플레이스 |
| [SkillHub](https://www.skillhub.club) | Claude Skills & Agent Skills 마켓플레이스 |
| [BuildWithClaude Plugins](https://buildwithclaude.com/plugins) | 플러그인 디렉토리 |
| [Claude Hub](https://www.claude-hub.com/) | Claude Code 리소스 허브 |
| [ClaudeMarketplaces](https://claudemarketplaces.com/) | Claude Code 플러그인 마켓플레이스 |

## Awesome Lists

### Claude Code

| Name | Description |
|------|-------------|
| [awesome-claude-code (hesreallyhim)](https://github.com/hesreallyhim/awesome-claude-code) | 스킬, 훅, 슬래시커맨드, 에이전트 오케스트레이터, 플러그인 |
| [awesome-claude-code (jqueryscript)](https://github.com/jqueryscript/awesome-claude-code) | 도구, IDE 통합, 프레임워크 |
| [awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) | 135 에이전트, 35 스킬, 42 커맨드, 150+ 플러그인, 19 훅 |
| [awesome-claude-skills (ComposioHQ)](https://github.com/ComposioHQ/awesome-claude-skills) | Claude Skills, 리소스, 도구 |
| [awesome-claude-skills (travisvn)](https://github.com/travisvn/awesome-claude-skills) | Claude Skills 큐레이션 |
| [awesome-claude-plugins (ComposioHQ)](https://github.com/ComposioHQ/awesome-claude-plugins) | 커맨드, 에이전트, 훅, MCP 서버 확장 플러그인 |
| [awesome-claude (webfuse)](https://github.com/webfuse-com/awesome-claude) | Anthropic Claude 전반 |

### Codex CLI

| Name | Description |
|------|-------------|
| [awesome-codex-cli](https://github.com/milisp/awesome-codex-cli) | Codex CLI 리소스, 도구, 튜토리얼 |
| [awesome-codex-skills](https://github.com/ComposioHQ/awesome-codex-skills) | 실용적 Codex 스킬 |

### Gemini CLI

| Name | Description |
|------|-------------|
| [awesome-gemini-cli](https://github.com/Piebald-AI/awesome-gemini-cli) | Gemini CLI 도구, 확장, 리소스 |
| [awesome-gemini-cli-extensions](https://github.com/Piebald-AI/awesome-gemini-cli-extensions) | Gemini CLI 확장 큐레이션 |

### Cross-Platform & General

| Name | Description |
|------|-------------|
| [awesome-cli-coding-agents](https://github.com/bradAGI/awesome-cli-coding-agents) | 80+ CLI 코딩 에이전트 디렉토리 |
| [awesome-skills](https://github.com/gmh5225/awesome-skills) | CC, CX, GC, CP 에이전트 스킬 |
| [awesome-ai-coding-tools](https://github.com/ai-for-developers/awesome-ai-coding-tools) | AI 코딩 도구 큐레이션 |
| [awesome-code-ai (Sourcegraph)](https://github.com/sourcegraph/awesome-code-ai) | AI 코딩 도구 (어시스턴트, 완성, 리팩터링) |
| [awesome-ai-agents-2026](https://github.com/caramaschiHG/awesome-ai-agents-2026) | 300+ AI 에이전트 리소스 |
| [awesome-llm-agents](https://github.com/kaushikb11/awesome-llm-agents) | LLM 에이전트 프레임워크 |
| [Awesome-Code-LLM](https://github.com/codefuse-ai/Awesome-Code-LLM) | 코드용 언어 모델링 연구 (TMLR) |
| [awesome-ai-cli](https://github.com/MustCodeAl/awesome-ai-cli) | AI 기반 CLI 큐레이션 |
| [awesome-local-llm](https://github.com/rafska/awesome-local-llm) | 로컬 LLM 실행 플랫폼/도구 |

---

## SDK & Programmatic Access

| Name | Description | 호환성 |
|------|-------------|--------|
| Claude Code CLI (`-p` flag) | 비대화형 모드. CI/CD, 스크립트용. `--output-format stream-json` | `CC` |
| [Claude Agent SDK (Python/TS)](https://platform.claude.com/docs/en/agent-sdk/overview) | Claude Code 프로그래밍 제어 | `CC` |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | OpenAI 멀티 에이전트 워크플로우 SDK | `CX` |
| [Google ADK](https://cloud.google.com/agent-development-kit) | Google 에이전트 개발 킷 | `GC` |

---

## Contributing

PR을 통해 새로운 도구나 리소스를 추가해주세요! 다음을 포함해주세요:
- 도구 이름 및 GitHub/웹사이트 링크
- 간단한 설명
- 호환성 태그 (`CC`, `CX`, `GC`, `OC`, `AD`, `GS`, `AP`, `CP`, `MCP`, `ALL`)

## License

[CC0 1.0 Universal](LICENSE)
