<a id="dive-into-claude-code"></a>

# Claude Code 깊이 살펴보기

*오늘과 미래의 AI 에이전트 시스템 설계 공간*

<p align="center">
  <img src="../../assets/main_structure.png" width="85%" alt="Claude Code의 상위 수준 시스템 구조">
</p>

<p align="center">
  <a href="https://arxiv.org/pdf/2604.14228v3"><img src="https://img.shields.io/badge/Paper-PDF-blue.svg?logo=adobeacrobatreader&logoColor=white" alt="논문"></a>
  <a href="https://arxiv.org/abs/2604.14228"><img src="https://img.shields.io/badge/arXiv-2604.14228-b31b1b.svg" alt="arXiv"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-CC--BY--NC--SA--4.0-lightgrey.svg" alt="라이선스"></a>
  <a href="https://github.com/VILA-Lab/Dive-into-Claude-Code/stargazers"><img src="https://img.shields.io/github/stars/VILA-Lab/Dive-into-Claude-Code?style=social" alt="스타"></a>
  <a href="#contributing"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PR 환영"></a>
</p>

<p align="center">
  <a href="../../README.md">English</a> | <a href="../../README_zh.md">中文</a> | <b>한국어</b> | <a href="./README_ja.md">日本語</a> | <a href="./README_ru.md">Русский</a> | <a href="./README_vi.md">Tiếng Việt</a> | <a href="./README_ar.md">العربية</a> | <a href="./README_es.md">Español</a> | <a href="./README_pt.md">Português (Brasil)</a>
</p>

> **Claude Code(v2.1.88, TypeScript 파일 약 1,900개, 코드 약 51만 2천 줄)의 아키텍처를 소스 코드 수준에서 종합적으로 분석합니다. 커뮤니티 분석 모음, 에이전트 개발자를 위한 설계 공간 가이드, 시스템 간 비교도 함께 제공합니다.**

> [!TIP]
> **요약** Claude Code v2.1.88 소스를 분석한 커뮤니티 자료에 따르면, AI 의사결정 로직은 전체 코드의 약 1.6%를 차지합니다. 나머지 98.4%는 권한, 컨텍스트 관리, 도구 라우팅, 복구를 담당하는 운영 인프라입니다. 에이전트 루프 자체는 단순한 `while` 루프입니다. 이 저장소와 설계 가이드는 루프를 둘러싼 인프라를 중점적으로 다룹니다.

---

<a id="table-of-contents"></a>

## 목차

**논문에서 다루는 내용**

- [🌟 주요 발견](#key-highlights)
- [📖 읽기 가이드](#reading-guide)
- [🏗️ 아키텍처 한눈에 보기](#architecture-at-a-glance)
- [🧭 가치와 설계 원칙](#values-and-design-principles)
- [🔄 에이전트 쿼리 루프](#the-agentic-query-loop)
- [🛡️ 안전과 권한](#safety-and-permissions)
- [🧩 확장성](#extensibility)
- [🧠 컨텍스트와 메모리](#context-and-memory)
- [👥 하위 에이전트에 위임](#subagent-delegation)
- [💾 세션 영속성](#session-persistence)

**논문 밖의 자료**

- [🛰️ 에이전트 설계 공간의 새로운 동향](#new-signals-in-the-agent-design-space)
- [🛠️ 나만의 AI 에이전트를 만드는 설계 가이드](#build-your-own-ai-agent-a-design-guide)
- [⚖️ Claude Code·OpenClaw·Hermes-Agent 비교](#cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent)
- [🔎 설계 질문별 자료 찾기](#find-resources-by-design-question)
- [🌐 커뮤니티 프로젝트와 연구](#community-projects--research)
- [🚀 그 밖에 주목할 AI 에이전트 프로젝트](#other-notable-ai-agent-projects)
- [🤝 기여하기](#contributing)
- [🔖 인용](#citation)

---

<a id="key-highlights"></a>

## 주요 발견

- **작은 의사결정 루프.** 커뮤니티 추정치에 따르면 분석한 코드 중 AI 의사결정 로직은 약 1.6%입니다. 권한 검사, 컨텍스트 관리, 복구는 훨씬 큰 인프라 계층에 속합니다.
- **가치 5개 → 원칙 13개 → 구현.** 모든 설계 결정은 인간의 결정권, 안전, 신뢰성, 역량, 적응성으로 거슬러 올라갑니다.
- **분석 범위를 제한하고 한도를 넘으면 승인을 요청.** 기존 셸 파서 경로에서는 하위 명령이 50개를 초과하면 `ask` 결정이 내려집니다.
- **CVE 2건이 드러낸 신뢰 승인 전 실행 구간.** 이전 릴리스에서는 사용자가 신뢰 확인 대화상자에서 승인하기 *전에* MCP 서버가 연결되고 설정 파일의 환경 변수가 적용됐습니다.
- **시스템 전반에 걸친 하네스는 재구현하기 어렵습니다.** 루프는 쉽게 복제할 수 있지만 훅, 분류기, 압축, 격리까지 구현하기는 어렵습니다.

---

<a id="reading-guide"></a>

## 읽기 가이드

| 독자 | 먼저 읽을 내용 | 이어서 읽을 내용 |
|:----------------|:-----------|:----------|
| **에이전트 개발자** | [나만의 에이전트 만들기](../../docs/build-your-own-agent.md) | [아키텍처 심층 분석](../../docs/architecture.md) |
| **보안 연구자** | [안전과 권한](#safety-and-permissions) | [아키텍처의 안전 계층](../../docs/architecture.md#seven-independent-safety-layers) |
| **제품 관리자** | [주요 발견](#key-highlights) | [가치와 원칙](#values-and-design-principles) |
| **연구자** | [논문 전문(arXiv)](https://arxiv.org/abs/2604.14228) | [커뮤니티 자료](#community-projects--research) |

`파일 1,884개` ·  `약 51만 2천 줄` ·  `v2.1.88` ·  `안전 계층 7개` ·  `컨텍스트 관리 5단계` ·  `도구 최대 54개` ·  `훅 이벤트 27개` ·  `확장 메커니즘 4개` ·  `권한 모드 7개`

아키텍처 섹션에서는 **Claude Code v2.1.88**을 설명합니다. [12월 7일 출처 노트](../../docs/agent-design-space-source-notes.md#refresh-2026-12-07)에는 최근 릴리스 변경 사항과 검증 실무, 하네스 비용 연구를 정리했습니다.

기본 PDF 링크는 [2026년 10월 10일자 arXiv v3](https://arxiv.org/abs/2604.14228v3)를 엽니다. 버전 3에서는 계층형 아키텍처(그림 3)와 컨텍스트 도식(그림 6)을 새로 그렸습니다. 세션 재개 동작과 이전 버전의 신뢰 승인 전 실행 구간도 더 명확히 설명합니다. [arXiv v2](https://arxiv.org/abs/2604.14228v2)와 [2026년 4월 저장소 PDF](../../paper/Dive_into_Claude_Code.pdf)는 이전 버전으로 열람할 수 있습니다.

---

<details open>
<summary><a id="architecture-at-a-glance"></a><h2>아키텍처 한눈에 보기</h2></summary>

Claude Code는 운영 환경의 모든 코딩 에이전트가 마주하는 **네 가지 설계 질문**에 다음과 같이 답합니다.

| 질문 | Claude Code의 답 |
|:---------|:---------------------|
| 추론은 어디서 이루어지는가? | 모델이 추론하고 하네스가 규칙을 집행합니다. 커뮤니티 추정치로는 의사결정 로직이 약 1.6%, 인프라가 98.4%입니다. |
| 실행 엔진은 몇 개인가? | 모든 인터페이스(CLI, SDK, IDE)가 하나의 `queryLoop`를 사용합니다. |
| 기본 안전 정책은 무엇인가? | 거부 우선이며, 우선순위는 거부 > 승인 요청 > 허용입니다. 가장 엄격한 규칙을 적용합니다. |
| 가장 큰 리소스 제약은 무엇인가? | 컨텍스트 창은 이전 모델에서 약 20만 토큰, Claude 4.6 시리즈에서 100만 토큰입니다. 각 컨텍스트 관리 단계는 자체 조건을 충족할 때 실행됩니다. |

시스템은 **5개 아키텍처 계층**에 걸쳐 **7개 구성 요소**(사용자 → 인터페이스 → 에이전트 루프 → 권한 시스템 → 도구 → 상태와 영속성 → 실행 환경)로 나뉩니다.

<p align="center">
  <img src="../../assets/layered_architecture.png" width="100%" alt="하위 시스템을 5개 계층으로 나눈 구조">
</p>

> [!NOTE]
> 안전 계층 7개, 9단계 턴 파이프라인, 컨텍스트 관리 5단계 등을 자세히 살펴보려면 **[아키텍처 심층 분석](../../docs/architecture.md)**을 참고하세요.

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="values-and-design-principles"></a><h2>가치와 설계 원칙</h2></summary>

아키텍처는 **인간의 가치 5가지**에서 출발하여 **설계 원칙 13개**를 거쳐 구현으로 이어집니다.

| 가치 | 핵심 개념 |
|:------|:----------|
| **인간의 결정권** | 권한 주체의 계층 구조를 통해 사람이 통제권을 유지합니다. 사용자가 요청의 93%를 승인한 결과 승인 피로가 드러났습니다. Anthropic은 이에 대응해 권한 경계를 다시 설계했습니다. |
| **안전, 보안, 개인정보 보호** | 사용자의 주의가 느슨해져도 시스템이 안전을 지킵니다. 7개 안전 메커니즘을 갖췄습니다. |
| **신뢰할 수 있는 실행** | 의도한 대로 실행합니다. 정보를 수집하고 행동한 뒤 결과를 검증하며, 문제가 생기면 정상적으로 복구합니다. |
| **역량 확대** | “제품이 아니라 Unix 유틸리티.” 인프라는 모델이 행동하는 데 필요한 컨텍스트와 도구를 제공합니다. |
| **상황에 맞는 적응** | CLAUDE.md 계층 구조, 단계별 확장성, 시간이 지나며 달라지는 신뢰 수준을 갖췄습니다. |

<details>
<summary><b>설계 원칙 13개</b></summary>

| 원칙 | 설계 질문 |
|:----------|:----------------|
| 기본 거부와 사람에게 판단 요청 | 알 수 없는 행동은 허용할지, 차단할지, 사람에게 판단을 맡길지? |
| 단계별 신뢰 수준 | 권한을 한 수준으로 고정할지, 사용자가 시간에 따라 여러 수준을 오갈 수 있게 할지? |
| 심층 방어 | 안전 경계를 하나만 둘지, 여러 경계를 겹쳐 둘지? |
| 외부에 정의하는 프로그래밍 가능 정책 | 정책을 코드에 고정할지, 수명 주기 훅을 지원하는 외부 설정으로 둘지? |
| 한정된 리소스로서의 컨텍스트 | 한 번에 잘라낼지, 단계별 파이프라인으로 관리할지? |
| 추가 전용 영속 상태 | 수정 가능한 상태, 스냅샷, 추가 전용 로그 중 무엇을 사용할지? |
| 최소한의 스캐폴딩과 충실한 하네스 | 스캐폴딩과 운영 인프라 중 어디에 투자할지? |
| 규칙보다 가치 우선 | 경직된 절차를 따를지, 결정론적 보호 장치 안에서 상황에 따라 판단할지? |
| 여러 메커니즘을 조합할 수 있는 확장성 | API 하나를 제공할지, 비용이 다른 여러 메커니즘을 계층별로 둘지? |
| 되돌릴 수 있는 정도를 반영한 위험 평가 | 모든 행동을 같은 강도로 감독할지, 되돌릴 수 있는 행동은 감독을 완화할지? |
| 파일 기반의 투명한 설정과 메모리 | 내부를 보기 어려운 DB, 임베딩, 사용자가 볼 수 있는 파일 중 무엇을 사용할지? |
| 격리된 하위 에이전트 경계 | 컨텍스트와 권한을 공유할지, 격리할지? |
| 원활한 복구와 복원력 | 오류와 함께 중단할지, 사용자 개입 없이 복구할지? |

</details>

논문은 **AI의 도움이 개발자의 학습에 어떤 영향을 주는지**도 살펴봅니다. [개발자가 처음 접하는 Python 라이브러리를 배우는 과정을 살펴본 무작위 배정 연구](https://arxiv.org/abs/2601.20245v3)에서 AI의 도움을 받은 그룹은 작업 직후 치른 27점 만점의 퀴즈에서 평균 점수가 4.15점 더 낮았습니다.

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="the-agentic-query-loop"></a><h2>에이전트 쿼리 루프</h2></summary>

<p align="center">
  <img src="../../assets/iteration.png" width="60%" alt="실행 중 턴 처리 흐름">
</p>

핵심은 **ReAct 패턴을 따르는 while 루프**입니다. 컨텍스트 구성 → 모델 호출 → 도구 호출 분배 → 권한 검사 → 실행 → 반복 순서로 진행합니다. 스트리밍 이벤트를 차례로 내보내는 `AsyncGenerator`로 구현되어 있습니다.

**모델을 호출하기 전**, 컨텍스트 관리는 예산 축소(Budget Reduction) → Snip → Microcompact → Context Collapse → Auto-Compact의 다섯 단계를 순서대로 검토합니다. 기능 활성화 조건, 설정, 임곗값에 따라 컨텍스트를 실제로 변경하는 단계가 달라집니다.

**턴마다 9단계 파이프라인을 거칩니다.** 설정 확인 → 상태 초기화 → 컨텍스트 구성 → 조건부 컨텍스트 관리 → 모델 호출 → 도구 호출 분배 → 권한 검사 → 도구 실행 → 중단 조건 확인

**두 가지 실행 경로**
- `StreamingToolExecutor`는 도구 호출이 스트리밍으로 들어오는 즉시 실행을 시작해 지연을 줄입니다.
- 대체 경로인 `runTools`는 도구를 동시 실행에 안전한 도구와 단독 실행이 필요한 도구로 분류합니다.

**복구 방법**으로는 최대 출력 토큰 한도의 단계적 상향(최대 3회 재시도), 문제 발생 시 압축(턴당 1회), 프롬프트 길이 초과 처리, 스트리밍 실패 시 대체 경로 사용, 예비 모델로 전환이 있습니다.

**중단 조건 5개**는 도구 미사용, 최대 턴 수 도달, 컨텍스트 초과, 훅 개입, 명시적 중단입니다.

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="safety-and-permissions"></a><h2>안전과 권한</h2></summary>

<p align="center">
  <img src="../../assets/permission.png" width="75%" alt="권한 검사 단계">
</p>

**권한 모드 7개**가 단계별 신뢰 수준을 구성합니다. `plan` → `default` → `acceptEdits` → `auto`(ML 분류기) → `dontAsk` → `bypassPermissions`(그리고 내부용 `bubble`).

**거부 우선** 원칙에 따라 규칙을 평가할 때 넓은 범위에 적용되는 거부가 좁은 범위의 허용보다 우선합니다. **안전 계층 7개**는 도구 필터링, 권한 결정, 훅, 샌드박싱을 포괄합니다. v2.1.88에서는 세션의 권한 우회 플래그와 컴퓨터 사용 기능의 앱 허용 목록을 대화 기록에 저장하지 않습니다. 새 프로세스에서 재개한 세션에는 두 값이 없으며, 이 임시 상태는 영구 권한 설정과 별개입니다.

> [!WARNING]
> **분석 범위 제한.** 기존 파서는 이벤트 루프가 막히지 않도록 하위 명령의 개별 분석을 제한합니다. 해당 경로에서 하위 명령이 50개를 초과하면 `ask`를 반환합니다. 이 대체 경로에서는 명령을 실행하기 전에 별도의 승인 결정을 요청합니다.

<details>
<summary><b>자세히 보기 — 권한 부여 파이프라인, 자동 모드 분류기, CVE</b></summary>

**권한 부여 파이프라인**은 사전 필터링(거부된 도구 제거) → PreToolUse 훅 → 거부 우선 규칙 평가 → 권한 처리기로 이어집니다. 처리 경로는 조정자, 스웜 작업자, 선행 분류기, 대화형 처리의 네 가지입니다.

**자동 모드 분류기**(`yoloClassifier.ts`)는 내부·외부 권한 템플릿을 사용하여 LLM을 별도로 호출합니다. 빠른 필터링과 단계별 추론의 두 단계로 동작합니다.

**신뢰 승인 전 실행 구간.** 수정된 CVE 2건의 근본 원인은 같습니다. 이전 릴리스에서는 초기화 중 사용자가 신뢰 확인 대화상자에서 승인하기 *전에* MCP 서버가 연결되고 설정 파일의 환경 변수가 적용됐습니다. 이 때문에 거부 우선 파이프라인을 거치지 않고 높은 권한으로 실행될 수 있는 구간이 생겼습니다. 분석한 v2.1.88 스냅샷의 표준 대화형 시작 경로에서는 신뢰를 승인한 뒤에야 훅 실행, 프로젝트 MCP 서버 연결, 안전 허용 목록 밖의 프로젝트 설정 환경 변수 적용이 가능합니다.

</details>

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="extensibility"></a><h2>확장성</h2></summary>

<p align="center">
  <img src="../../assets/extensibility.png" width="85%" alt="세 가지 개입 지점, 구성·모델 호출·실행">
</p>

**확장 메커니즘은 네 가지**로 훅, 스킬, 플러그인, MCP가 있습니다. 컨텍스트 비용은 모델에 제공하는 지침, 정의, 결과에 따라 달라집니다. 각 메커니즘은 루프의 세 지점인 **assemble()**(모델이 보는 내용), **model()**(호출할 수 있는 도구), **execute()**(행동의 실행 여부와 방식)에 개입합니다.

**도구 모음 구성은 5단계**로 진행됩니다. 기본 도구 열거(최대 54개) → 모드별 필터링 → 거부 규칙에 따른 사전 필터링 → MCP 통합 → 중복 제거

**훅 이벤트 27개**를 5개 범주로 나누며, 실행 방식은 셸, LLM 평가, 웹훅, 검증용 하위 에이전트의 4가지입니다.

**플러그인 매니페스트**는 명령, 에이전트, 스킬, 훅, MCP 서버, LSP 서버, 출력 스타일, 채널, 설정, 사용자 구성의 10가지 구성 요소 유형을 지원합니다.

**스킬**의 SKILL.md는 YAML 프런트 매터 필드를 15개 이상 지원합니다. SkillTool은 현재 컨텍스트에 내용을 추가하고, AgentTool은 격리된 컨텍스트를 생성합니다.

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="context-and-memory"></a><h2>컨텍스트와 메모리</h2></summary>

<p align="center">
  <img src="../../assets/context.png" width="95%" alt="컨텍스트 구성">
</p>

**정해진 순서의 출처 9개**를 바탕으로 컨텍스트 창을 구성합니다. CLAUDE.md 지침은 **사용자 컨텍스트**로 들어갑니다. 프롬프트 지침은 모델의 행동을 안내하고, 권한 검사와 샌드박스는 모델 외부에서 접근 범위를 제한합니다. 이 버전의 메모리는 **파일 기반**이므로 내용을 확인하고 편집하며 버전을 관리할 수 있습니다.

**CLAUDE.md의 4단계 계층**은 관리형(`/etc/`) → 사용자(`~/.claude/`) → 프로젝트(`CLAUDE.md`, `.claude/rules/`) → 로컬(`CLAUDE.local.md`, Git 추적 제외) 순입니다.

**컨텍스트 관리의 다섯 단계**는 각각 자체 실행 조건을 갖습니다. 예산 축소(Budget Reduction) → Snip → Microcompact → Context Collapse(원본을 보존하는 읽기 시점 투영) → Auto-Compact(모델이 요약 작성).

**메모리 검색**에서는 LLM이 메모리 파일의 헤더를 훑고 관련 파일을 최대 5개 선택합니다. 임베딩과 벡터 유사도는 사용하지 않습니다.

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="subagent-delegation"></a><h2>하위 에이전트에 위임</h2></summary>

<p align="center">
  <img src="../../assets/subagent.png" width="90%" alt="하위 에이전트 아키텍처">
</p>

**기본 제공 유형 6개**(Explore, Plan, General-purpose, Guide, Verification, Statusline)와 `.claude/agents/*.md`로 정의하는 사용자 지정 에이전트가 있습니다. 사이드체인에 작업자별 대화 기록을 보존하며, 짧은 결과를 반환해 상위 에이전트의 컨텍스트에 들어가는 내용을 제한할 수 있습니다. 워크트리, 원격, 프로세스 내 모드는 각각 다른 실행 구성을 제공합니다. 파일 접근 범위와 권한은 컨텍스트 분리 이외의 설정에도 좌우됩니다. 조정에는 POSIX `flock()`을 사용합니다.

**SkillTool과 AgentTool.** SkillTool은 현재 컨텍스트에 지침을 추가하고 AgentTool은 다른 컨텍스트에 작업을 위임합니다. 토큰 비용은 수행한 작업과 반환한 결과에 따라 달라집니다.

**권한 재정의.** 상위 에이전트가 `bypassPermissions`/`acceptEdits`/`auto` 모드인 경우를 제외하고 하위 에이전트의 `permissionMode`를 적용합니다. 사용자의 명시적 결정이 항상 우선합니다.

**사용자 지정 에이전트**의 YAML 프런트 매터는 tools, disallowedTools, model, effort, permissionMode, mcpServers, hooks, maxTurns, skills, 메모리 범위, 백그라운드 실행 플래그, 격리 모드를 지원합니다.

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="session-persistence"></a><h2>세션 영속성</h2></summary>

<p align="center">
  <img src="../../assets/session_compact.png" width="75%" alt="세션 영속성과 컨텍스트 압축">
</p>

세션 이력은 추가 전용 JSONL 대화 기록, 전역 프롬프트 이력, 하위 에이전트 사이드체인에 보존됩니다. v2.1.88에서는 세션 권한 우회 플래그와 컴퓨터 사용 기능의 앱 허용 목록을 대화 기록에 저장하지 않습니다. `--resume`으로 시작한 새 프로세스에는 두 값이 없지만, 실행 중인 세션 안에서 재개하거나 분기하면 이미 부여된 권한을 유지합니다. 영구 정책, 세션 모드, 임시 권한은 각각 유효 기간이 다릅니다.

**메시지 체인 보정.** 압축 경계에 `headUuid`/`anchorUuid`/`tailUuid`를 기록합니다. 세션 로더가 읽기 시점에 메시지 체인을 보정하므로 디스크의 원본을 보존합니다.

**체크포인트.** `--rewind-files`에 사용하는 파일 이력 체크포인트는 `~/.claude/file-history/<sessionId>/`에 저장됩니다.

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="new-signals-in-the-agent-design-space"></a><h2>에이전트 설계 공간의 새로운 동향</h2></summary>

Claude Code는 구체적인 출발점을 제공합니다. 모델은 행동을 선택하고 이를 둘러싼 시스템은 도구, 컨텍스트, 권한, 복구를 관리합니다. 최근 연구와 제품은 이러한 설계 선택을 장기 작업 전체로 확장합니다. 일을 어떻게 나누고, 중단 후 무엇을 남기며, 어떤 경험을 재사용하고, 다음 단계로 넘어가기 전에 어떤 증거를 확인할지 다룹니다.

| 설계에 주는 시사점 | 에이전트 개발에 적용하는 방법 | 대표 자료 |
|:---|:---|:---|
| **그래프 엔지니어링은 관계를 명시합니다** | 작업 의존성, 에이전트 책임, 런타임 상태를 각각 표현합니다. 그래프 노드에도 자체적으로 행동을 결정하는 에이전트를 둘 수 있습니다. | [그래프 엔지니어링 서베이](https://arxiv.org/abs/2608.21156), [Agent Graph](https://github.com/context4ai/agent-graph/tree/387f80db65bf20a61bc666b4fa885200fcedad08) |
| **장기 작업에는 명시적인 런타임 상태가 필요합니다** | 목표, 세션, 작업자, 체크포인트, 결과 전달을 명시적으로 추적합니다. 복구하려면 미완료 행동마다 책임 주체가 분명해야 합니다. | [Cursor 클라우드 에이전트](https://cursor.com/blog/cloud-agent-lessons), [Google Managed Agents](https://blog.google/innovation-and-ai/technology/developers-tools/managed-agents-gemini-api/), [Microsoft Agent 365](https://www.microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations/), [Databricks Omnigent](https://www.databricks.com/blog/introducing-omnigent-meta-harness-combine-control-and-share-your-agents) |
| **컨텍스트와 메모리에는 수명 주기 규칙이 필요합니다** | 작업 컨텍스트와 재사용 가능한 메모리를 각 수명에 맞게 관리합니다. 기억한 경험의 출처, 범위, 갱신 규칙, 검색 비용을 명확히 표시합니다. | [LangChain Context Hub](https://www.langchain.com/blog/introducing-context-hub), [AWS AgentCore](https://aws.amazon.com/blogs/machine-learning/break-the-context-window-barrier-with-amazon-bedrock-agentcore/), [Anthropic 관리형 에이전트 메모리](https://platform.claude.com/docs/en/managed-agents/memory) |
| **접근 제한에는 실행 경계가 필요합니다** | 권한, 네트워크 접근 범위, 파일시스템 접근, 자격 증명 보관, 테넌트 격리, 샌드박싱을 아키텍처에 포함합니다. | [Codex Windows 샌드박스](https://openai.com/index/building-codex-windows-sandbox/), [Codex 안전하게 실행하기](https://openai.com/index/running-codex-safely/), [Anthropic 자체 호스팅 샌드박스](https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes) |
| **도구와 스킬은 공급망을 이룹니다** | 도구, 스킬, 플러그인의 출처와 버전을 관리합니다. 설치 정책, 업데이트 정책, 서버 신원, 행동 승인을 각각 정의합니다. | [NSA MCP 보안](https://www.nsa.gov/Portals/75/documents/Cybersecurity/CSI_MCP_SECURITY.pdf), [GitHub MCP 허용 목록](https://github.blog/changelog/2026-04-16-copilot-cli-supports-custom-registry-based-mcp-allowlists/), [A2A 주요 성과](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year) |
| **사용자는 실행 전반을 제어할 수 있어야 합니다** | 목표, 계획, 승인, 실행 중단, 검토할 수 있는 변경 사항, 상위 판단 요청을 지원합니다. 여러 에이전트에 쓰기 권한이 있으면 각각의 책임을 분명히 합니다. | [어디서나 Codex 사용하기](https://openai.com/index/work-with-codex-from-anywhere/), [Copilot 클라우드 에이전트](https://github.blog/changelog/2026-04-01-research-plan-and-code-with-copilot-cloud-agent), [Cognition 다중 에이전트](https://cognition.ai/blog/multi-agents-working) |
| **진행을 제어하는 판단도 별도로 평가해야 합니다** | 작업자가 한 단계를 실행하는 능력과 함께, 에이전트가 언제 진행하고 검증하고 도움을 요청하고 중단할지 평가합니다. | [LoopArena](https://arxiv.org/abs/2608.28281) |
| **관측 데이터를 실제 개선과 검증으로 이어야 합니다** | 실행 추적 기록을 바탕으로 검증 가능한 실패 가설을 세웁니다. 관련 작업에서 변경안을 검증하고, 회귀 테스트로 기존 성과를 보호하며, 새 사례에서도 개선 효과를 확인합니다. | [LangSmith Engine](https://www.langchain.com/blog/how-we-built-langsmith-engine-our-agent-for-improving-agents), [OpenAI 에이전트 개선 루프](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop), [AWS AgentCore Evaluations](https://aws.amazon.com/blogs/machine-learning/build-reliable-ai-agents-with-amazon-bedrock-agentcore-evaluations/) |

[그래프 엔지니어링 서베이](https://arxiv.org/abs/2608.21156)는 작업 그래프, 에이전트 그래프, 런타임 상태 그래프를 중심으로 이 논의를 정리합니다. 저자들은 선행 그래프 기반 시스템을 바탕으로 이 프레임워크를 제안했습니다. 가이드에서 다루는 추론, 위임, 영속성의 설계 결정과도 맞닿아 있습니다.

[Codex 로컬 메모리](https://learn.chatgpt.com/docs/customization/memories)를 활성화하면 선별된 경험이 세션 간에 이어집니다. 작업 컨텍스트 관리에는 별도 선택지가 있습니다. [v0.153.4는 요약 기반 압축을 유지](https://github.com/openai/codex/blob/3d2ee51ca2d5db578f328aa75e20aa22c0197c9a/codex-rs/core/src/compact.rs)하고, [실험적 컨텍스트 관리 모드](https://learn.chatgpt.com/docs/config-file/config-reference)는 노트, 검색할 수 있는 이력, 새 컨텍스트 창을 사용합니다. 이 실험 모드는 장기 작업을 여러 창에 걸쳐 이어 가는 방식을 바꾸며, 세션 간에 활용할 경험을 백그라운드에서 추출하는 기능과 구분됩니다.

이 실험 옵션은 [Codex CLI 0.153.0에서 출시](https://github.com/openai/codex/releases/tag/rust-v0.153.0)되었습니다. 기본값은 비활성화이며 계정과 백엔드에 따라 제약이 있습니다. 9월 6일 소스 변경으로 모델 지원 여부를 검사하고 번들 GPT-6-Astra 모델을 지원 대상으로 표시합니다. [출처 노트](../../docs/agent-design-space-source-notes.md#source-codex-context-management)는 이 후속 소스 변경과 v0.153.4를 구분합니다. 이 변경은 컨텍스트 관리 프로토콜과 모델 통합에 관한 것입니다. 공개 자료만으로는 모델 내부에 새로운 형태의 영구 메모리가 생겼다고 볼 근거가 없습니다.

그래프는 완료된 실행을 검토하는 데 쓸 수 있습니다. 에이전트 통신에는 메시지 전달 규칙이 필요하고, 메모리에는 불러오기와 수정 규칙이 필요합니다. 모델, 프롬프트, 스킬을 변경할 때는 명시적인 인수 테스트가 필요합니다. 출처와 날짜, 버전은 [9월 15일 출처 노트](../../docs/agent-design-space-source-notes.md#refresh-2026-09-15)에 정리되어 있습니다.

최근 릴리스와 연구에도 사례가 있습니다. Claude Code는 v2.1.287에서 플러그인 mod를 처음 명시했습니다. 플러그인 mod는 Claude Code 프로세스에서 실행되며 조직 정책이 허용하는 범위 안에서 도구 호출을 승인할 수 있습니다. VS Code 확장에서는 현재 턴을 멈춰도 백그라운드 에이전트가 계속 실행될 수 있습니다. 재시도와 롤백에는 행동의 중복 실행을 막는 규칙과, 원격 시스템에 적용한 변경을 포함해 부수 효과를 되돌릴 방법이 필요합니다. 하네스 간에 측정된 차이가 동일한 구성의 반복 실행에서 생기는 변동폭 이내인 경우도 있으며, 고정된 LLM 평가기가 내는 오류도 평가 대상 에이전트 버전에 따라 달라질 수 있습니다. 출처와 날짜, 버전은 [10월 6일 출처 노트](../../docs/agent-design-space-source-notes.md#refresh-2026-10-06)에 정리되어 있습니다.

[설계 가이드](../../docs/build-your-own-agent.md)에서 이러한 선택을 자세히 다룹니다. [출처 노트](../../docs/agent-design-space-source-notes.md#september-2026)에는 검토한 버전, 발행일, 증거의 한계를 기록했습니다.

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="build-your-own-ai-agent-a-design-guide"></a><h2>나만의 AI 에이전트를 만드는 설계 가이드</h2></summary>

> Claude Code의 아키텍처와 여기서 살펴본 여러 시스템을 바탕으로 에이전트를 설계할 때 내려야 할 결정을 정리한 가이드입니다.

운영 환경에 배포하는 에이전트라면 다음 항목을 결정해야 합니다.

| 결정 사항 | 질문 | 주요 고려 사항 |
|:---------|:-------------|:------------|
| [**추론이 이루어지는 위치**](../../docs/build-your-own-agent.md#decision-1-where-does-reasoning-live) | 모델과 하네스에 각각 어느 정도의 로직을 둘 것인가? | 코드가 담당할 의존성과 검사, 모델이 담당할 결정을 정합니다. |
| [**기본 안전 정책**](../../docs/build-your-own-agent.md#decision-2-what-is-your-safety-posture) | 해로운 행동을 어떻게 막을 것인가? | 각 통제 수단의 적용 범위와 검사만으로 판단할 수 없을 때의 동작을 정합니다. |
| [**컨텍스트 관리**](../../docs/build-your-own-agent.md#decision-3-how-do-you-manage-context) | 모델에는 무엇이 보이는가? | 현재 대화의 토큰 예산과 재사용할 경험의 수명 주기를 별도로 관리합니다. |
| [**확장성**](../../docs/build-your-own-agent.md#decision-4-how-do-you-handle-extensibility) | 확장을 어떻게 연결할 것인가? | 확장 검색, 설치, 업데이트, 실행 권한을 각각 정합니다. |
| [**하위 에이전트 아키텍처**](../../docs/build-your-own-agent.md#decision-5-how-do-subagents-work) | 컨텍스트를 공유할 것인가, 격리할 것인가? | 작업별 책임, 컨텍스트 경계, 각 작업자가 반환할 증거를 정의합니다. |
| [**세션 영속성**](../../docs/build-your-own-agent.md#decision-6-how-do-sessions-persist) | 어떤 상태가 이어지는가? | 현재 정책에 따라 작업 상태를 복원하며, 임시로 부여한 권한의 유효 기간을 명시합니다. |

**[설계 가이드 전문 읽기](../../docs/build-your-own-agent.md)**

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent"></a><h2>Claude Code·OpenClaw·Hermes-Agent 비교</h2></summary>

표는 논문 10절의 여섯 가지 설계 질문을 따릅니다. Claude Code v2.1.88, `462d8e3bc0` 시점의 [OpenClaw](https://github.com/openclaw/openclaw), `f1f42a7b9f` 시점의 [Hermes Agent](https://github.com/NousResearch/hermes-agent) 스냅샷을 비교합니다. OpenClaw는 여러 채널에서 쓸 수 있는 개인 비서 게이트웨이입니다. Hermes Agent는 여러 배포 환경을 지원합니다. 소스 버전은 [연구 방법 부록](https://arxiv.org/html/2604.14228v3#A1.SS1)을 참고하세요.

| 설계 항목 | Claude Code (v2.1.88) [![스타](https://img.shields.io/github/stars/anthropics/claude-code.svg?style=social&label=Star)](https://github.com/anthropics/claude-code) | OpenClaw [![스타](https://img.shields.io/github/stars/openclaw/openclaw.svg?style=social&label=Star)](https://github.com/openclaw/openclaw) | Hermes-Agent [![스타](https://img.shields.io/github/stars/NousResearch/hermes-agent.svg?style=social&label=Star)](https://github.com/NousResearch/hermes-agent) |
|:---|:---|:---|:---|
| **시스템 범위와 배포** | 코딩을 위한 사용자별 CLI / SDK / IDE 인터페이스. 모든 진입점이 하나의 `queryLoop` 비동기 제너레이터를 사용합니다. | 로컬 우선 WebSocket 게이트웨이(기본 포트 18789, 기본적으로 루프백에 바인딩되며 다른 주소도 설정 가능). 약 23개 메시징 채널을 내장 에이전트 런타임에 연결합니다. macOS, iOS, Android용 연동 앱을 제공합니다. | `hermes`(대화형 CLI), `hermes-agent`(프로그래밍 방식 런타임), `hermes-acp`(ACP 서버)의 세 진입점이 있습니다. 게이트웨이 어댑터는 LRU 방식으로 캐시한 세션별 AIAgent 인스턴스에 메시지를 전달합니다(최대 128개, 유휴 TTL 1시간). `hermes mcp serve`로 MCP 서버도 실행합니다. |
| **신뢰 모델과 보안** | 행동별 거부 우선 평가, 권한 모드 7개, LLM 기반 자동 모드 분류기(`yoloClassifier` / `sideQuery`)를 사용합니다. 세션별 권한 상태(세션 우회 플래그, 앱 허용 목록 상태)를 대화 기록에 저장하지 않아 새 프로세스에서 재개한 세션에는 이 상태가 없습니다. | 게이트웨이마다 신뢰하는 운영자 1명, DM 페어링 코드, 발신자 허용 목록, 게이트웨이 인증을 사용합니다. 에이전트별 도구 허용·거부 정책이 있으며, Docker / SSH / OpenShell 샌드박싱은 명시적으로 활성화해야 합니다(기본 비활성화). `non-main` 모드는 메인 세션 이외에만 샌드박스를 적용합니다. 서로 신뢰하지 않는 테넌트 간 격리는 명시적으로 지원하지 않습니다. | 위험한 명령은 패턴으로 감지하고, 승인 상태는 세션별로 관리합니다. CLI는 대화형으로, 게이트웨이는 비동기로 승인을 묻습니다. 보조 LLM을 쓰는 스마트 승인은 저위험 명령을 자동 승인합니다. 영구 허용 목록은 `config.yaml`에 저장합니다. 하위 에이전트 작업자 스레드는 기본적으로 위험한 명령을 자동 거부합니다(배치·cron 실행에서는 `subagent_auto_approve`를 선택적으로 활성화). |
| **에이전트 런타임과 도구** | 단일 `queryLoop` 비동기 제너레이터가 이벤트를 스트리밍합니다. 도구 레지스트리는 환경과 기능 설정에 따라 달라집니다. API 호출 전 압축(Snip, Microcompact, Context Collapse, Auto-Compact)은 조건부로 실행되며, Auto-Compact는 먼저 세션 메모리 압축을 시도합니다. | 게이트웨이 RPC 디스패치에 에이전트 런타임이 내장됩니다. `agent` RPC는 매개변수를 검증한 뒤 즉시 요청을 수락하고 비동기로 실행하며, 수명 주기 및 스트림 이벤트를 게이트웨이 프로토콜을 통해 전달합니다. 세션별 큐에서 순차 실행하며 전역 실행 큐도 선택적으로 둘 수 있습니다. | 턴마다 명시적인 반복 횟수 한도와 추가 호출 슬롯을 둔 while 루프입니다. 턴별 체크포인트 중복 제거를 수행하며 게이트웨이의 `step_callback` 훅은 반복마다 실행됩니다. 보조 모델의 컨텍스트 압축은 처음과 끝을 보존하며 중간 턴을 요약합니다. |
| **확장 아키텍처** | 훅, 스킬, 플러그인, MCP의 네 확장 메커니즘. 모델에 노출하는 내용에 따라 컨텍스트 비용이 달라집니다. 훅 이벤트 27개와 플러그인 구성 요소 유형 10개를 지원합니다. | 문서화된 기능 범주 12개를 제공하는 매니페스트 중심 플러그인 시스템. 중앙 레지스트리가 도구, 채널, 제공자 설정, 훅, HTTP 경로, CLI 명령, 서비스를 노출합니다. 별도의 스킬 계층은 여러 출처(워크스페이스가 최우선)와 ClawHub 공개 레지스트리를 사용합니다. `openclaw mcp`는 MCP 서버 인터페이스와 외부 MCP 서버에 연결할 클라이언트 레지스트리를 모두 제공합니다. | `plugins/`에 기본 플러그인 12개(context_engine, disk-cleanup, example-dashboard, google_meet, hermes-achievements, image_gen, kanban, memory, observability, platforms, spotify, strike-freedom-cockpit)를 제공합니다. MCP 서버(`mcp_serve.py`)는 도구 10개를 노출하고, ACP 어댑터(`acp_adapter/`)는 Hermes를 ACP 서버로 노출합니다. |
| **메모리와 컨텍스트** | 4단계 CLAUDE.md 계층, API 호출 전 압축(Snip, Microcompact, Context Collapse, Auto-Compact), 파일 기반 Markdown 메모리를 고르는 LLM을 사용합니다. | 워크스페이스 초기화 파일(AGENTS.md, SOUL.md, TOOLS.md, IDENTITY.md, USER.md)과 조건에 따라 BOOTSTRAP.md / HEARTBEAT.md / MEMORY.md를 사용합니다. 별도 메모리 시스템(MEMORY.md, `memory/YYYY-MM-DD.md`의 일일 노트, 선택적 DREAMS.md)을 갖춥니다. 임베딩 제공자를 설정하면 벡터와 키워드를 함께 검색합니다. 실험적 dreaming 기능으로 장기 메모리를 선별하며, 압축 제공자를 바꿀 수 있습니다. | FTS5 전문 검색과 WAL 모드 동시 읽기를 지원하는 SQLite 상태 저장소를 사용합니다. 압축으로 세션이 분할되면 `parent_session_id` 체인으로 연결합니다. `plugins/memory/`에 교체 가능한 메모리 백엔드 8개(byterover, hindsight, holographic, honcho, mem0, openviking, retaindb, supermemory)를 제공하고, 보조 LLM의 압축은 별도 컨텍스트 관리 계층으로 둡니다. |
| **다중 에이전트 아키텍처** | 사이드체인 대화 기록을 통해 하위 에이전트에 위임합니다. 기본 에이전트 정의 6개(빌드와 모드에 따라 사용 가능)와 사용자 지정 에이전트가 있습니다. 상위 에이전트에는 요약 메시지 하나를 반환합니다(프로세스 내 실행이나 대화 기록을 볼 수 있는 경우에는 내부 세부 정보를 더 많이 보존). 에이전트 격리 설정에는 `worktree`와 `remote`가 있으며, 스웜 경로에는 `in-process` 팀원 백엔드가 있습니다. | 두 계층으로 구성합니다. (1) 다중 에이전트 라우팅. 채널별 에이전트는 격리되어 각자 워크스페이스, 인증 프로필, 세션 저장소, 모델 구성을 가집니다. 결정론적 바인딩 규칙으로 작업을 전달합니다. (2) 하위 에이전트 위임. `maxSpawnDepth`는 1~5 범위이며 기본값은 1, 권장값은 2입니다. 깊이에 따라 도구 정책이 달라지며, 프로젝트 비전(VISION.md)은 에이전트 계층 구조 프레임워크를 기본으로 삼는 방식을 배제합니다. | `delegate_task` 도구는 `ThreadPoolExecutor`에서 하위 AIAgent 인스턴스를 생성합니다(상위는 하위 작업이 완료될 때까지 대기). 하위마다 새 대화 이력과 자체 `task_id`, 제한된 도구 모음이 있습니다(`DELEGATE_BLOCKED_TOOLS`가 `delegate_task`, `clarify`, `memory`, `send_message`, `execute_code`를 제거). 기본 깊이는 `MAX_DEPTH = 1`이며 최대 3까지 설정할 수 있습니다. 기본 동시 하위 에이전트 수는 3개입니다. |

**비교에서 드러나는 점은 세 가지입니다.** 첫째, **배포 환경**이 나머지 설계를 좌우합니다. 사용자별 코딩 CLI는 행동별 승인과 단일 실행 루프를 택합니다. 다중 채널 게이트웨이는 외곽의 신뢰 경계와 채널에 연결된 에이전트를 택합니다. 여러 환경에 배포하는 메시징·클라우드 에이전트는 선택적 컨테이너·클라우드 격리와 LLM 기반 스마트 승인, 백엔드를 교체할 수 있는 메모리 계층을 택합니다. 둘째, **확장 계층에서 시스템별 차이가 가장 뚜렷합니다.** Claude Code는 네 가지 확장 메커니즘을 제공하고, OpenClaw는 게이트웨이 레지스트리에서 확장 기능을 관리하며, Hermes-Agent는 기본 플러그인과 다른 에이전트가 연결할 수 있는 MCP·ACP 서버 인터페이스를 제공합니다. 셋째, **메모리 아키텍처에는 다양한 선택지가 있습니다.** Claude Code는 열어 볼 수 있는 Markdown 파일을, OpenClaw는 파일에 선택적 벡터 검색과 실험적 dreaming을 더한 형태를, Hermes-Agent는 전체 텍스트 검색 인덱스(FTS5)와 전용 벡터·RAG 제공자를 포함한 교체형 플러그인 백엔드 8개를 사용합니다. 이 표는 같은 설계 공간에서 세 시스템이 어떤 선택을 했는지 보여줍니다.

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<a id="find-resources-by-design-question"></a>

## 설계 질문별 자료 찾기

위 섹션에서는 각 설계 질문에 Claude Code가 어떻게 답하는지 살펴봤습니다. 아래 목록은 자료 유형별로 구성되어 있습니다. 다음 표에서 설계 질문에 해당하는 자료를 바로 찾을 수 있습니다.

| 설계 질문 | Claude Code의 답 | 관련 외부 자료 |
|:---|:---|:---|
| **한 턴은 실제로 어떻게 실행되는가?** 에이전트 루프, 도구 호출 분배, 복구. | [에이전트 쿼리 루프](#the-agentic-query-loop) | [아키텍처 분석](#architecture-analysis) · [오픈소스 재구현](#open-source-reimplementations) · [코딩 에이전트 CLI](#coding-agent-clis-and-ide-harnesses) · [하네스 엔지니어링](#general-harness-engineering-design-space-resources) |
| **누구에게 어떤 권한이 있는가?** 권한, 승인, 샌드박싱. | [안전과 권한](#safety-and-permissions) | [보안 연구와 사고 사례](#security-research--incidents) · [런타임과 샌드박스 인프라](#runtime--sandbox-infrastructure) · [제품 문서](#product-documentation) · [학술 논문](#related-academic-papers) |
| **시스템을 어떻게 확장하는가?** 훅, 스킬, 플러그인, MCP. | [확장성](#extensibility) | [스킬과 하네스 확장](#skills-and-harness-extensions) · [MCP 생태계](#mcp-ecosystem) · [제품 문서](#product-documentation) |
| **모델에는 무엇이 보이는가?** 컨텍스트 구성, 메모리, 압축. | [컨텍스트와 메모리](#context-and-memory) | [메모리와 영속 컨텍스트](#memory-and-persistent-context) · [블로그 글과 기술 문서](#blog-posts--technical-articles) · [학술 논문](#related-academic-papers) |
| **작업을 어떻게 나누는가?** 하위 에이전트, 팀, 오케스트레이션. | [하위 에이전트에 위임](#subagent-delegation) | [에이전트 프레임워크와 오케스트레이션](#agent-frameworks-and-orchestration) · [여러 업체의 엔지니어링 사례](#cross-vendor-code-agent-engineering) · [시스템 비교](#cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent) |
| **다시 시작해도 무엇이 남는가?** 세션, 체크포인트, 영속성. | [세션 영속성](#session-persistence) | [런타임과 샌드박스 인프라](#runtime--sandbox-infrastructure) · [여러 업체의 엔지니어링 사례](#cross-vendor-code-agent-engineering) |
| **제대로 작동했는지 어떻게 확인하는가?** 평가, 벤치마크, 실행 추적 분석. | [새로운 동향에서 다룬 개선과 검증](#new-signals-in-the-agent-design-space) | [평가와 벤치마크](#evaluation--benchmarks) · [학술 논문](#related-academic-papers) |

여러 설계 항목에 걸친 변화는 [에이전트 설계 공간의 새로운 동향](#new-signals-in-the-agent-design-space)에서 다룹니다.

---

<details>
<summary><a id="community-projects--research"></a><h2>커뮤니티 프로젝트와 연구</h2></summary>

Claude Code 아키텍처와 관련된 저장소와 재구현 프로젝트, 학술 논문을 선별해 정리했습니다.

<a id="official-anthropic-resources"></a>

### Anthropic 공식 자료

논문 전반에서 인용한 1차 출처로, Anthropic이 직접 공개한 엔지니어링 자료와 연구, 제품 문서를 모았습니다.

<a id="research--engineering-blogs"></a>

#### 연구와 엔지니어링 블로그

| 글 | 주제 |
|:--------|:------|
| [효과적인 에이전트 만들기](https://www.anthropic.com/research/building-effective-agents) | 무거운 프레임워크보다 단순하고 조합 가능한 패턴을 우선한다는 기본 원칙을 설명합니다. |
| [AI 에이전트를 위한 효과적인 컨텍스트 엔지니어링](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | 컨텍스트 선별과 토큰 예산 관리. |
| [Claude 5 세대 모델의 새로운 컨텍스트 엔지니어링 원칙](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) | Anthropic은 새 모델용 Claude Code의 시스템 프롬프트를 80% 이상 줄이고도 자사의 코딩 평가에서 측정 가능한 성능 저하를 발견하지 못했습니다. 일괄 규칙 대신 모델의 판단을, 도구 사용 예시 대신 더 명확한 인터페이스를, 시작 시 미리 불러오는 컨텍스트 대신 필요할 때 로드하는 스킬과 도구 정의를 권장합니다. 더 넓게는 모델이 바뀔 때마다 하네스를 검토하고 불필요한 지침을 걷어내야 한다는 내용입니다. |
| [Claude Platform으로 비용 절감과 성능 개선](https://claude.com/blog/reducing-cost-and-improving-performance-with-claude-platform), [Claude로 평가 설계와 힐클라이밍 자동화하기](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) | 9월 8일, Anthropic은 Claude API 스킬의 prompt-audit, hillclimb, cost-optimize 워크플로를 소개했습니다. 평가가 주어지면 hillclimb은 학습 사례를 바탕으로 변경하고 최종 구성은 따로 떼어 둔 테스트 세트에서 평가합니다. 9월 28일 후속 글에서는 코드베이스에 평가를 만들고 채점기의 일관성과 인프라 장애를 확인하는 `build-eval`을 추가했습니다. 힐클라이밍에 앞서 평가 잡음이 적용할 가치가 있는 최소 개선 폭보다 작은지 확인하며, 최종 개선이 잡음 범위 안이면 병합을 권장하지 않습니다. Anthropic 자체 사례이며 독립적인 재현은 아직 이루어지지 않았습니다. |
| [Anthropic 엔지니어가 아이디어를 AI 에이전트로 만드는 방법](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) | 12월 7일: Anthropic의 포워드 디플로이드 엔지니어는 프로덕션 시스템의 스냅샷으로 평가를 만들고, 이를 모의 MCP 서버로 제공합니다. 평가 버전마다 내용을 고정하고, 홀드아웃 세트를 따로 두며, 실패를 수정하기 전에 클러스터링하고, 출시 전에는 에이전트를 섀도 모드로 실행합니다. |
| [모든 작업에 맞는 하네스, Claude Code의 동적 워크플로](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code) | Anthropic이 설명하는 프로그래밍 방식의 하위 에이전트 오케스트레이션 설계. 분류 후 실행, 분산 후 종합, 적대적 검증, 생성 후 선별, 토너먼트, 완료까지 반복이라는 여섯 가지 재사용 가능한 패턴을 제시합니다. 조정 상태를 단일 모델 컨텍스트에서 여러 격리 에이전트를 실행하고 다시 실행할 수 있는 스크립트로 옮깁니다. |
| [Claude의 프롬프트 캐싱](https://www.anthropic.com/news/prompt-caching) | 캐시 읽기 비용은 10%, 쓰기 비용은 125%이며 기본 TTL은 5분입니다. Claude Code가 압축할 때 캐시를 고려하도록 설계한 배경이 되는 플랫폼 기능입니다. |
| [장시간에 걸친 애플리케이션 개발을 위한 하네스 설계](https://anthropic.com/engineering/harness-design-long-running-apps) | 자율 풀스택 개발을 위한 하네스 아키텍처와 다중 에이전트 패턴. |
| [Claude Code 자동 모드로 더 안전하게 권한 승인 생략하기](https://www.anthropic.com/engineering/claude-code-auto-mode) | ML 분류기로 승인을 자동화하는 방법을 설명합니다. 승인율 93% 수치의 출처입니다. |
| [Claude Code의 기본값이 된 자동 모드](https://claude.com/blog/auto-mode-default-in-claude-code) | 자동 모드가 Pro, Max, Team 요금제의 기본값이 됩니다(2026년 8월 7일 발표, 8월 14일 배포 완료). Enterprise와 API 환경(Claude API, Bedrock, Vertex, Foundry)은 사용자가 직접 활성화해야 합니다. 테스터 1,053명의 연구가 근거입니다. 수동 검토는 주입된 위험 명령의 13.6%를 잡아냈고 분류기는 89%를 잡아냈습니다. 유해 행동이 발생한 세션 비율은 수동 승인 시 6.3%에서 2.4%로 줄었습니다. 위의 자동 모드 엔지니어링 글 이후, 이 기능을 기본값으로 바꾼 후속 이정표입니다. |
| [권한 요청을 넘어, 더 안전하고 자율적인 Claude Code](https://www.anthropic.com/engineering/claude-code-sandboxing) | 샌드박스 기반 보안으로 권한 승인 요청을 84% 줄였습니다. |
| [제품별로 Claude의 실행 범위를 제한하는 방법](https://www.anthropic.com/engineering/how-we-contain-claude) | claude.ai, Claude Code, Cowork의 실행 범위 제한(2026년 5월). Claude Code의 사용자 참여형 샌드박스, 승인 피로, 사고 영향 범위 제한을 다룹니다. |
| [허니토큰으로 AI 에이전트의 실행 범위 제한하기](https://www.anthropic.com/research/honeytokens) | 12월 3일: 허니토큰은 에이전트가 보지 말아야 할 곳에 놓아 둔 미끼 문자열입니다. 추론 훅이 각 프롬프트를 검사하고, 컨텍스트에 미끼가 나타나는 즉시 응답을 중단합니다. 참조 구현 도구는 오류에 해당 토큰을 그대로 담아 돌려주므로 상위 에이전트도 멈춥니다. Anthropic은 기록된 샌드박스 탈출을 재생해 본 결과, 이 토큰이 그중 약 93%를 막았을 것이며 탈출이 없었던 세션에서는 오탐도 없었다고 추정합니다. |
| [실제 사용에서 AI 에이전트의 자율성 측정하기](https://anthropic.com/research/measuring-agent-autonomy) | 사용을 장기 추적한 결과, 경험이 쌓이면서 자동 승인율이 약 20%에서 40% 이상으로 늘었습니다. |
| [에이전트 코딩과 지속되는 전문성의 이점](https://www.anthropic.com/research/claude-code-expertise) | Anthropic이 실제 역할 분담을 처음 정량화했습니다. 사람은 계획 결정의 약 70%를 맡지만 실행 결정은 약 20%만 맡습니다. 프롬프트 하나에서 Claude 행동이 평균 약 10회 발생하며, 사람이 다시 개입하기까지 100회가 넘는 구간도 있습니다. 논문의 인간 통제 지점과 감독 비용 관련 주장을 뒷받침하는 실증 자료입니다. |
| [안전하고 신뢰할 수 있는 에이전트 개발을 위한 프레임워크](https://www.anthropic.com/news/our-framework-for-developing-safe-and-trustworthy-agents) | 책임 있는 에이전트 배포를 위한 거버넌스 프레임워크. |
| [AI가 스스로를 개발할 때](https://www.anthropic.com/institute/recursive-self-improvement) | Anthropic Institute가 재귀적 자기 개선을 살펴봅니다. AI가 AI 개발을 가속하는 방식, 연구 방향 설정과 연구 판단력의 격차, 거버넌스 시나리오를 다룹니다. |
| [관리형 에이전트 확장, 추론과 실행 분리](https://www.anthropic.com/engineering/managed-agents) | 추론, 실행, 세션을 분리하는 호스팅 서비스 아키텍처. |
| [최근 Claude Code 품질 보고에 관한 업데이트](https://www.anthropic.com/engineering/april-23-postmortem) | 품질이 저하됐다는 인식의 배경에 있던 세 가지 버그의 사후 분석. 추론 강도 기본값, 캐시 최적화 버그, 시스템 프롬프트 변경을 다룹니다. |
| [Claude Opus 4.8 소개](https://www.anthropic.com/news/claude-opus-4-8) | 2026년 5월 모델 업데이트. 판단력과 솔직함이 개선되어 언급 없이 넘어간 코드 결함이 약 4분의 1로 줄었고, 자율 실행이 길어졌습니다. 동적 워크플로를 연구 프리뷰로 선보였습니다. |
| [Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5) | Anthropic은 2026년 6월 동일한 기반 모델에 두 이름을 붙여 공개했습니다. Fable 5는 일부 요청을 Opus 4.8로 보내는 보호 장치를 적용해 일반용으로 출시했고, Mythos 5는 제한된 그룹에 제공했습니다. Anthropic은 자사의 소프트웨어 엔지니어링 및 에이전트 코딩 벤치마크에서 높은 성과를 보고했습니다. |
| [Fable 5와 Mythos 5 접근 중단에 관한 성명](https://www.anthropic.com/news/fable-mythos-access) | Anthropic의 Fable 5 및 Mythos 5 접근 중단 성명. 미국 수출 통제 지침(2026년 6월 12일)은 외국 국적자의 접근을 제한했으나, Anthropic은 출시 며칠 만에 전 세계 모든 사용자의 두 모델 접근을 차단했습니다. [재배포 발표](https://www.anthropic.com/news/redeploying-fable-5)에 따르면 7월 1일 Fable 5의 전 세계 접근이 재개되었고 Mythos 5는 미국 내 일부 조직에 다시 제공되었습니다. |

<a id="product-documentation"></a>

#### 제품 문서

| 문서 | 주제 |
|:---------|:------|
| [Claude Code v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336), [v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) | 자동 모드가 작업을 검사할 수 없을 때 VS Code, 데스크톱 앱, 백그라운드 에이전트는 이제 이런 작업 대부분을 거부하지 않고 사용자에게 묻습니다. 반면 `claude -p`와 SDK 실행은 `is_error: true`와 종료 코드 1로 끝납니다. Claude Desktop 자체 MCP 서버의 경우 훅이 `built_in` 플래그를 받습니다. 재시작 후 백그라운드 세션은 중지되거나 취소된 턴을 더 이상 다시 실행하지 않습니다. |
| [Claude Code v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333), [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) | 로컬 `/code-review`는 기본 브랜치 루트의 `REVIEW.md`를 읽습니다. `/claude-api harness-audit`는 이전 모델에 맞춰 작성된 하네스 코드를 찾아 변경안을 diff로 보여 줍니다. `Interrupt` 훅은 턴을 중단한 주체를 알려 줍니다. |
| [Claude Projects 베타](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise) | 조율 세션이 여러 스레드를 시작하면 각 스레드는 프로젝트 지침을 이어받아 병렬로 작업합니다. 클라우드 스레드는 프로젝트 메모리를 쓸 수 있고 노트북을 닫아도 계속 실행됩니다. 새 프로젝트는 구성원별로 생성됩니다. 대상 Team 조직에서는 12월 9일부터 순차적으로 기본 활성화됩니다. Enterprise 조직은 소유자가 기능을 켤 수 있습니다. |
| [Code Mode](https://code.claude.com/docs/en/code-mode) | Claude Code v2.1.323에서 도입한 실험 기능으로, 사용자가 직접 켜야 합니다. JavaScript 스크립트로 여러 도구 호출을 묶고 선택한 출력만 반환할 수 있습니다. 도구 권한과 훅은 계속 적용됩니다. |
| [Skills over MCP](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) | 호환되는 서버는 도구와 함께 스킬을 제공합니다. 클라이언트는 필요할 때 스킬을 불러오며 서버가 스킬을 갱신할 수 있습니다. 스킬 배포 기능은 공개 베타이며, 발표에 따르면 파일 업로드는 추후 지원됩니다. |
| [Claude Ship](https://claude.com/resources/articles/introducing-claude-ship) | GitHub에서 PR 검토, 수정, 정책 기반 승인을 분리합니다. PR Steward와 Claude Approvals는 베타이며 기존 브랜치 보호와 필수 검사는 계속 적용됩니다. |
| [Claude Code의 작동 방식](https://code.claude.com/docs/en/how-claude-code-works) | 에이전트 루프, 도구, 터미널 자동화의 공식 개요. |
| [권한](https://code.claude.com/docs/en/permissions) | 계층형 권한 시스템, 모드, 세부 규칙. |
| [훅](https://code.claude.com/docs/en/hooks) | 이벤트 27개의 훅 레퍼런스, 실행 모델, 수명 주기 이벤트. |
| [Mods](https://code.claude.com/docs/en/plugins/mods/overview), [조직의 mod 관리](https://code.claude.com/docs/en/plugins/mods/admin) | v2.1.287(2026년 10월 1일)에 처음 명시되었습니다. Mod는 플러그인으로 배포하는 JavaScript 또는 TypeScript 함수입니다. 샌드박스 없이 Claude Code 프로세스에서 실행되며 도구 호출, 프롬프트, 권한 검사, 인터페이스 이벤트를 관찰하거나 다시 쓰거나 응답할 수 있습니다. 권한 요청이 표시되기 전에 도구 호출을 승인할 수 있지만 요청 화면의 표시 내용은 변경할 수 없습니다. 관리형 설정이 적용되거나 Team 또는 Enterprise로 로그인하면 내장 보호 장치가 먼저 로드됩니다. 관리자가 `allowModsToOverrideDenyRules`를 설정하지 않은 경우의 거부 규칙과 관리형 `PreToolUse` 훅이 사용자 mod에 우선하며, 보호 장치가 관리형 설정을 읽지 못하면 사용자 mod를 거부합니다. `ask` 규칙으로 승인이 요청될 호출도 사용자 mod가 승인할 수 있으며, 자동 모드에서는 해당 호출이 분류기를 거치지 않습니다. 거부 규칙은 mod 자체의 파일 및 프로세스 호출에 적용되지 않으며, 신뢰하지 않는 디렉터리에서 대화형 세션을 시작하면 신뢰 확인에 응답할 때까지 mod를 로드하지 않습니다. |
| [메모리](https://code.claude.com/docs/en/memory) | CLAUDE.md 계층, 자동 메모리, 학습한 선호도. |
| [프로그래밍 방식의 도구 호출](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) | 첫 베타는 2025년 11월에 출시되었습니다. 현재 문서는 클라이언트 도구 결과를 기다리는 동안 일시 중지했다가 같은 컨테이너에서 재개하는 Python 코드를 설명합니다. 클라이언트는 결과와 함께 컨테이너 ID를 반환합니다. 모델은 프로그램의 최종 출력을 받으므로 프로그램이 먼저 원시 도구 데이터를 처리할 수 있습니다. |
| [하위 에이전트](https://code.claude.com/docs/en/sub-agents) | 특정 작업에 특화되어 격리된 보조 에이전트, 사용자 지정 프롬프트, 도구 접근. |
| [동적 워크플로로 대규모 하위 에이전트 조정하기](https://code.claude.com/docs/en/workflows) | Claude가 JavaScript 오케스트레이션 스크립트를 작성합니다. 백그라운드 런타임은 동시에 최대 16개, 총 최대 1,000개 하위 에이전트로 일을 나누고 컨텍스트 창 바깥의 스크립트 변수에 중간 상태를 보관합니다(v2.1.154 이상). 시작 승인 요청은 사용자의 권한 모드를 따르지만, 워크플로에서 시작한 하위 에이전트는 그 모드와 관계없이 항상 `acceptEdits`로 실행되고 세션의 도구 허용 목록을 상속하므로 실행 중 파일 편집이 자동 승인됩니다. |
| [자동 모드 구성](https://code.claude.com/docs/en/auto-mode-config) | 정책 엔진으로서 자동 모드 분류기를 가장 자세히 설명하는 공식 문서입니다. 우선순위는 `hard_deny` > `soft_deny` > `allow` > 사용자의 명시적 의도 순이며 규칙은 자연어로 작성합니다. 분류기는 CLAUDE.md를 읽고 공유 `.claude/settings.json`은 제외하므로, 저장소에 커밋한 설정이 스스로 권한을 부여할 수 없습니다. |
| [Claude Code 세션 팀 조정하기](https://code.claude.com/docs/en/agent-teams) | 에이전트 팀은 하위 에이전트와 다른 기본 구성 요소입니다. 팀원은 컨텍스트를 따로 유지하면서 메일함으로 메시지를 주고받으며, 파일 잠금으로 보호되는 작업 목록을 공유합니다. 목록은 의존성과 작업의 자율 선택을 지원합니다. 신뢰 경계에 따라 팀원이 사용자 대신 권한 요청을 승인하거나 거부된 작업을 다른 팀원에게 넘겨 제약을 우회할 수 없습니다. |
| [Claude Opus 4.8의 새로운 기능](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-8) | 대화 도중 프롬프트 캐시를 보존하는 시스템 메시지, 캐시 가능 프롬프트의 최소 길이 감소, 더 적은 압축과 개선된 압축 후 복구. |
| [Claude Sonnet 5의 새로운 기능](https://platform.claude.com/docs/en/about-claude/models/whats-new-sonnet-5) | 기존에 하네스가 조정하던 두 기능을 모델이 맡습니다. 수동 확장 사고가 사라졌고(`thinking: {budget_tokens: N}`은 이제 400을 반환), 기본값 이외의 `temperature`/`top_p`/`top_k`도 400을 반환합니다. 새 토크나이저는 같은 텍스트에서 토큰을 약 30% 더 생성하므로 실제로 사용할 수 있는 컨텍스트 예산도 모델에 따라 달라집니다. |
| [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md), [v2.1.299](https://github.com/anthropics/claude-code/releases/tag/v2.1.299) | 릴리스 노트. 동적 워크플로와 Opus 4.8은 v2.1.154에 들어갔습니다. v2.1.178~v2.1.207(2026년 6~7월)에서는 하위 에이전트가 기본적으로 백그라운드에서 실행되며 `agent_needs_input`/`agent_completed` 훅을 사용합니다. 에이전트의 메시지는 여전히 사용자 승인으로 간주하지 않습니다. 기본 권한 모드의 이름이 Manual로 바뀌고 `Tool(param:value)` 규칙 문법(예: `Agent(model:opus)`)이 도입됩니다. 자동 모드는 저장소의 `.claude/settings.local.json`을 더 이상 읽지 않으며, `sandbox.credentials`는 샌드박스 명령이 자격 증명 파일과 비밀 환경 변수를 읽지 못하게 합니다. 이어 v2.1.215까지(2026년 7월), v2.1.212는 세션별 WebSearch 호출 및 하위 에이전트 생성 상한을 추가합니다(각각 기본 200회, 환경 변수로 조정). 2분 넘게 실행되는 MCP 도구 호출을 자동으로 백그라운드로 보내고, `/fork`를 백그라운드 세션으로 전환하는 한편 기존 세션 내 동작은 `/subtask`로 분리합니다. Task 도구의 `mode` 매개변수를 폐기 예정으로 지정해 하위 에이전트가 상위 세션의 권한 모드를 상속하도록 하며, 계획 모드에서는 파일을 수정하는 Bash 명령을 승인 요청 없이 자동 실행하지 않습니다. v2.1.214는 EndConversation 도구를 추가하고 데몬 주소를 바꾸는 플래그를 포함한 `docker` 명령에 권한을 요구합니다. `Edit(src/**)`처럼 단일 세그먼트를 가진 규칙이 `<cwd>/src`에만 적용되어야 하는데 트리 어디의 중첩 `src/`에도 쓰기를 자동 승인하던 범위 오류도 수정했습니다. v2.1.221~v2.1.224(2026년 8월)에는 자격 증명 파일 마스킹, 머신 간 `SendMessage`/`ListAgents`, `claude self-hosted-runner`를 추가합니다. 다른 세션에서 수신한 메시지는 권한 검토를 거치며, 워크트리, 동적 import, 정책 우회, 숨겨진 명령, 끝 슬래시가 있는 `denyRead`의 우회 경로도 닫았습니다. 자격 증명 마스킹은 구조화된 추출, JWT 클레임, AWS 요청 재서명으로 확대되었고 샌드박스 위반을 복구 피드백으로 모델에 반환합니다. v2.1.225~v2.1.233(2026년 8월)에서는 Pro, Max, Team 요금제의 기본값이 자동 모드로 바뀝니다. 하위 에이전트 분기가 기본적으로 활성화되어 `fork` 하위 에이전트가 상위 컨텍스트와 프롬프트 캐시를 상속합니다. 세션 간 메시징에는 `@name` 멘션과 수신 승인·보류 제어가 추가됩니다. 새 모델에서 할 일과 작업 추적 도구를 기본적으로 제거하고(`CLAUDE_CODE_ENABLE_TODO_TOOLS=1`로 복원), NTLM 자격 증명이 노출되던 Windows NT 장치 접두사 경로 검증 우회도 막았습니다. 9월 8~14일 릴리스 v2.1.265~271에서도 컨텍스트와 권한을 변경했습니다. 안정적인 프롬프트와 도구 정의를 기본적으로 기록하며, 압축 후 Claude에 현재 Git 상태를 전달합니다. 샌드박싱을 사용하는 자동 모드는 Bash, PowerShell, Monitor에 명령별 `allowed_domains`를 지원합니다. 지정된 관리형 MCP, 훅, 채널 설정을 읽지 못해도 제한은 유지됩니다. v2.1.271의 `--accept-command`는 마켓플레이스 명령 승인을 화면에 표시된 명령, 플러그인, 카탈로그에 연결합니다. 버전 및 조건은 [날짜별 출처 노트](../../docs/agent-design-space-source-notes.md#refresh-2026-09-15)를 참고하세요. v2.1.275~v2.1.290(2026년 9월 17일~10월 5일)은 CLAUDE.md가 없을 때 AGENTS.md를 읽고, 불러온 메모리의 보이지 않는 문자와 마크업을 모방한 태그를 무력화합니다. 프로젝트 설정으로 관리자가 강제한 샌드박스의 제한을 완화할 수 없게 했으며, 중첩 값 하나가 잘못되어도 관리형 설정 블록 전체를 버리지 않습니다. 권한 모드를 구성하지 않은 대화형 세션은 자동 모드로 시작합니다. 즉시 전송 키(ctrl+enter, Claude가 작업 중일 때 대기 중인 메시지를 전송)는 이제 턴을 취소하는 대신 실행 중인 도구를 백그라운드로 옮깁니다. VS Code에서 중지와 Escape는 현재 턴만 종료하며, 계속 실행되는 백그라운드 에이전트는 에이전트 맵에서 개별적으로 중지할 수 있습니다. 버전 및 조건은 [10월 6일 출처 노트](../../docs/agent-design-space-source-notes.md#refresh-2026-10-06)를 참고하세요. v2.1.291~v2.1.299(2026년 10월 6~14일)는 보호 훅이 실패하면 행동을 차단합니다. 명령·HTTP 훅에는 `onFailure: "block"`을 두고, 플러그인 훅이 행동을 받거나 응답을 반환할 수 없으면 기본적으로 거부합니다. 계획 모드는 훅이 허용한 쓰기도 실행하지 않으며, `UserPromptSubmit` 훅은 스킬 또는 슬래시 명령이 확장되기 전에 실행됩니다. MCP 허용 규칙은 지정한 서버에만 적용됩니다. 유휴 압축은 20만 토큰 이상인 대화를 약 54분간 유휴 상태로 두면 1시간짜리 프롬프트 캐시가 만료되기 전에 압축합니다. 하위 에이전트에는 별도의 `autoCompactWindow`가 주어집니다. 세션 재개 시 완료된 턴을 다시 실행하거나 승인된 도구 호출을 두 번 실행하는 문제도 해결했습니다. [10월 14일 출처 노트](../../docs/agent-design-space-source-notes.md#refresh-2026-10-14)를 참고하세요. |

<a id="architecture-analysis"></a>

### 아키텍처 분석

Claude Code 내부 설계에 대한 심층 분석입니다.

| 저장소 | 설명 |
|:-----------|:------------|
| [**ComeOnOliver/claude-code-analysis**](https://github.com/ComeOnOliver/claude-code-analysis) [![스타](https://img.shields.io/github/stars/ComeOnOliver/claude-code-analysis.svg?style=social&label=Star)](https://github.com/ComeOnOliver/claude-code-analysis) | 소스 트리 구조, 모듈 경계, 도구 목록, 아키텍처 패턴을 포괄적으로 역공학한 분석. |
| [**alejandrobalderas/claude-code-from-source**](https://github.com/alejandrobalderas/claude-code-from-source) [![스타](https://img.shields.io/github/stars/alejandrobalderas/claude-code-from-source.svg?style=social&label=Star)](https://github.com/alejandrobalderas/claude-code-from-source) | 18장, 약 400쪽 분량의 기술서. 독점 소스는 싣지 않고 직접 작성한 의사 코드만 사용합니다. |
| [**liuup/claude-code-analysis**](https://github.com/liuup/claude-code-analysis) [![스타](https://img.shields.io/github/stars/liuup/claude-code-analysis.svg?style=social&label=Star)](https://github.com/liuup/claude-code-analysis) | 시작 흐름, 쿼리 메인 루프, MCP 통합, 다중 에이전트 아키텍처를 다루는 중국어 심층 분석. |
| [**sanbuphy/claude-code-source-code**](https://github.com/sanbuphy/claude-code-source-code) [![스타](https://img.shields.io/github/stars/sanbuphy/claude-code-source-code.svg?style=social&label=Star)](https://github.com/sanbuphy/claude-code-source-code) | 영어·일본어·한국어·중국어 분석. 텔레메트리, 코드명, KAIROS, 미공개 도구 등 여러 영역을 다룹니다. |
| [**cablate/claude-code-research**](https://github.com/cablate/claude-code-research) [![스타](https://img.shields.io/github/stars/cablate/claude-code-research.svg?style=social&label=Star)](https://github.com/cablate/claude-code-research) | 내부 구현, Agent SDK, 관련 도구에 대한 독립 연구. |
| [**Yuyz0112/claude-code-reverse**](https://github.com/Yuyz0112/claude-code-reverse) [![스타](https://img.shields.io/github/stars/Yuyz0112/claude-code-reverse.svg?style=social&label=Star)](https://github.com/Yuyz0112/claude-code-reverse) | Claude Code의 LLM 상호작용을 시각화합니다. 로그 파서와 시각화 도구로 프롬프트, 도구 호출, 압축을 추적할 수 있습니다. |
| [**Piebald-AI/claude-code-system-prompts**](https://github.com/Piebald-AI/claude-code-system-prompts) [![스타](https://img.shields.io/github/stars/Piebald-AI/claude-code-system-prompts.svg?style=social&label=Star)](https://github.com/Piebald-AI/claude-code-system-prompts) | 릴리스별 공개 패키지에서 추출한 Claude Code 내부 프롬프트를 버전별로 추적한 말뭉치. 주 시스템 프롬프트, 내장 도구 설명, 하위 에이전트(Plan/Explore/Task)와 슬래시 명령 프롬프트, 시스템 알림 삽입을 포함하며 v2.0.14 이후 추적한 릴리스별 변경 기록을 제공합니다. 릴리스 후 몇 분 안에 업데이트됩니다. |
| [**AgiFlow/claude-code-prompt-analysis**](https://github.com/AgiFlow/claude-code-prompt-analysis) [![스타](https://img.shields.io/github/stars/AgiFlow/claude-code-prompt-analysis.svg?style=social&label=Star)](https://github.com/AgiFlow/claude-code-prompt-analysis) | 대화 세션 5개에서 수집한 API 요청 및 응답 로그. 재현 가능한 실제 데이터를 사용하는 실증 분석입니다. |

<a id="open-source-reimplementations"></a>

### 오픈소스 재구현

클린룸 방식으로 다시 구현한 프로젝트와 빌드할 수 있는 연구용 포크입니다.

| 저장소 | 설명 |
|:-----------|:------------|
| [**chauncygu/collection-claude-code-source-code**](https://github.com/chauncygu/collection-claude-code-source-code) [![스타](https://img.shields.io/github/stars/chauncygu/collection-claude-code-source-code.svg?style=social&label=Star)](https://github.com/chauncygu/collection-claude-code-source-code) | Claude Code 관련 커뮤니티 소스 자료를 모은 컬렉션. claw-code(Rust 포트), nano-claude-code(Python), 추출한 원본 소스 아카이브를 포함합니다. |
| [**777genius/claude-code-working**](https://github.com/777genius/claude-code-working) [![스타](https://img.shields.io/github/stars/777genius/claude-code-working.svg?style=social&label=Star)](https://github.com/777genius/claude-code-working) | 역공학을 통해 동작하는 CLI를 만들었습니다. Bun으로 실행할 수 있고, 청크 파일 450개 이상과 폴리필을 적용한 기능 플래그 31개가 있습니다. |
| [**T-Lab-CUHKSZ/claude-code**](https://github.com/T-Lab-CUHKSZ/claude-code) [![스타](https://img.shields.io/github/stars/T-Lab-CUHKSZ/claude-code.svg?style=social&label=Star)](https://github.com/T-Lab-CUHKSZ/claude-code) | CUHK-Shenzhen의 빌드 가능한 연구용 포크. 원시 TypeScript 스냅샷에서 빌드 시스템을 복원했습니다. |
| [**ruvnet/open-claude-code**](https://github.com/ruvnet/open-claude-code) [![스타](https://img.shields.io/github/stars/ruvnet/open-claude-code.svg?style=social&label=Star)](https://github.com/ruvnet/open-claude-code) | 매일 밤 자동 디컴파일과 재빌드를 수행합니다. 테스트 903개 이상, 도구 25개, MCP 전송 방식 4개, 권한 모드 6개를 갖췄습니다. |
| [**Enderfga/openclaw-claude-code**](https://github.com/Enderfga/openclaw-claude-code) [![스타](https://img.shields.io/github/stars/Enderfga/openclaw-claude-code.svg?style=social&label=Star)](https://github.com/Enderfga/openclaw-claude-code) | Claude/Codex/Gemini/Cursor를 위한 통합 ISession 인터페이스를 제공하는 OpenClaw 플러그인. 여러 에이전트의 협의 기능이 있습니다. |
| [**memaxo/claude_code_re**](https://github.com/memaxo/claude_code_re) [![스타](https://img.shields.io/github/stars/memaxo/claude_code_re.svg?style=social&label=Star)](https://github.com/memaxo/claude_code_re) | 축소된 번들의 역공학으로 공개 배포된 cli.js 파일의 난독화를 풀었습니다. |
| [**agentforce314/clawcodex**](https://github.com/agentforce314/clawcodex) [![스타](https://img.shields.io/github/stars/agentforce314/clawcodex.svg?style=social&label=Star)](https://github.com/agentforce314/clawcodex) | 여러 제공자의 LLM을 지원하는 Python 재구현. |
| [**ultraworkers/claw-code**](https://github.com/ultraworkers/claw-code) [![스타](https://img.shields.io/github/stars/ultraworkers/claw-code.svg?style=social&label=Star)](https://github.com/ultraworkers/claw-code) | 약 51만 2천 줄의 TypeScript 코드베이스를 약 2만 줄의 Rust로 줄인 클린룸 재구현. 하네스의 필수 부분과 부수적인 부분을 파악하는 데 도움이 됩니다. |

<a id="claude-code-guides--learning"></a>

### Claude Code 가이드와 학습 자료

Claude Code를 직접 익히기 위한 튜토리얼과 실습 과정입니다.

| 저장소 | 설명 |
|:-----------|:------------|
| [**shareAI-lab/learn-claude-code**](https://github.com/shareAI-lab/learn-claude-code) [![스타](https://img.shields.io/github/stars/shareAI-lab/learn-claude-code.svg?style=social&label=Star)](https://github.com/shareAI-lab/learn-claude-code) | “Bash만 있으면 된다”를 주제로, 실행 가능한 Python 에이전트와 웹 플랫폼을 제공하는 19장 입문 과정. 중국어·영어·일본어를 지원합니다. |
| [**FlorianBruniaux/claude-code-ultimate-guide**](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) [![스타](https://img.shields.io/github/stars/FlorianBruniaux/claude-code-ultimate-guide.svg?style=social&label=Star)](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) | 초보자부터 고급 사용자까지 아우르는 가이드. 운영 환경에 바로 쓸 수 있는 템플릿, 에이전트 워크플로 가이드, 치트시트를 제공합니다. |
| [**affaan-m/everything-claude-code**](https://github.com/affaan-m/everything-claude-code) [![스타](https://img.shields.io/github/stars/affaan-m/everything-claude-code.svg?style=social&label=Star)](https://github.com/affaan-m/everything-claude-code) | 스킬, 본능(instincts), 메모리, 보안, 리서치 우선 개발을 다루는 에이전트 하네스 최적화. |
| [**hesreallyhim/awesome-claude-code**](https://github.com/hesreallyhim/awesome-claude-code) [![스타](https://img.shields.io/github/stars/hesreallyhim/awesome-claude-code.svg?style=social&label=Star)](https://github.com/hesreallyhim/awesome-claude-code) | 스킬, 훅, 슬래시 명령, 에이전트 오케스트레이터, 플러그인 선별 목록. |
| [**nblintao/awesome-claude-code-postleak-insights**](https://github.com/nblintao/awesome-claude-code-postleak-insights) [![스타](https://img.shields.io/github/stars/nblintao/awesome-claude-code-postleak-insights.svg?style=social&label=Star)](https://github.com/nblintao/awesome-claude-code-postleak-insights) | 소스 유출 이후 발견한 내부 코드명(BUDDY, KAIROS, ULTRAPLAN), Undercover Mode, AutoDream 메모리 통합 등을 모았습니다. |
| [**rohitg00/awesome-claude-code-toolkit**](https://github.com/rohitg00/awesome-claude-code-toolkit) [![스타](https://img.shields.io/github/stars/rohitg00/awesome-claude-code-toolkit.svg?style=social&label=Star)](https://github.com/rohitg00/awesome-claude-code-toolkit) | 에이전트, 스킬, 명령, 플러그인, 훅, 규칙, 템플릿, MCP 설정을 묶은 툴킷. |

<a id="general-harness-engineering-design-space-resources"></a>

### 하네스 엔지니어링 설계 공간 전반의 자료

하네스 계층을 엔지니어링 실무로 설명하는 개념 글, 교육 과정, 코드 등 논문의 설계 공간 분석을 보완하는 외부 자료입니다.

| 저장소 | 설명 |
|:-----------|:------------|
| [**deusyu/harness-engineering**](https://github.com/deusyu/harness-engineering) [![스타](https://img.shields.io/github/stars/deusyu/harness-engineering.svg?style=social&label=Star)](https://github.com/deusyu/harness-engineering) | 하네스 엔지니어링의 개념부터 독립적인 실무 적용까지 다루는 학습 아카이브. 자체 개념 글, 독립적인 견해를 담은 글, 선별 번역을 제공합니다. |
| [**walkinglabs/learn-harness-engineering**](https://github.com/walkinglabs/learn-harness-engineering) [![스타](https://img.shields.io/github/stars/walkinglabs/learn-harness-engineering.svg?style=social&label=Star)](https://github.com/walkinglabs/learn-harness-engineering) | PDF 교재, 강의 계획, 종합 프로젝트를 포함한 프로젝트 기반 영어 과정. 지침, 상태, 검증, 범위, 세션 수명 주기의 다섯 하네스 하위 시스템을 중심으로 구성했습니다. |
| [**china-qijizhifeng/agentic-harness-engineering**](https://github.com/china-qijizhifeng/agentic-harness-engineering) [![스타](https://img.shields.io/github/stars/china-qijizhifeng/agentic-harness-engineering.svg?style=social&label=Star)](https://github.com/china-qijizhifeng/agentic-harness-engineering) | 코딩 에이전트의 하네스를 자동으로 발전시키는 관측 시스템. 메타 에이전트가 실행 추적을 읽어 시스템 프롬프트, 도구, 미들웨어, 스킬, 하위 에이전트, 메모리를 다시 작성합니다. |
| [**ZhangHanDong/harness-engineering-from-cc-to-ai-coding**](https://github.com/ZhangHanDong/harness-engineering-from-cc-to-ai-coding) [![스타](https://img.shields.io/github/stars/ZhangHanDong/harness-engineering-from-cc-to-ai-coding.svg?style=social&label=Star)](https://github.com/ZhangHanDong/harness-engineering-from-cc-to-ai-coding) | “Horse Book”(《马书》)은 Claude Code v2.1.88을 하네스 엔지니어링 사례로 살펴보는 중국어 mdBook입니다. 아키텍처, 프롬프트 엔지니어링, 컨텍스트 관리, 프롬프트 캐시, 보안, 개발자가 얻을 교훈을 다룹니다. |
| [**alchaincyf/loop-engineering-orange-book**](https://github.com/alchaincyf/loop-engineering-orange-book) [![스타](https://img.shields.io/github/stars/alchaincyf/loop-engineering-orange-book.svg?style=social&label=Star)](https://github.com/alchaincyf/loop-engineering-orange-book) | 花叔(HuaShu)의 쉬운 루프 엔지니어링 가이드로 중국어와 영어로 제공됩니다. 루프를 하네스보다 한 계층 위에 두고 루프의 역할과 필요한 구성 요소를 설명하며, Steinberger, Osmani, Anthropic Claude Code 팀의 기여를 언급합니다. |
| [**stanford-iris-lab/meta-harness**](https://github.com/stanford-iris-lab/meta-harness) [![스타](https://img.shields.io/github/stars/stanford-iris-lab/meta-harness.svg?style=social&label=Star)](https://github.com/stanford-iris-lab/meta-harness) | [Meta-Harness 논문](https://arxiv.org/abs/2603.28052)의 참조 구현. 모델을 고정한 채 후보 제안, 점수 산정, 파레토 프런티어 갱신을 반복해 하네스 자체(메모리, 검색, 컨텍스트 구성, 프롬프트, 도구 선택)를 탐색합니다. 수작업 설계에 의존하던 하네스를 최적화 대상으로 다룹니다. |

<a id="blog-posts--technical-articles"></a>

### 블로그 글과 기술 문서

| 글 | 주요 내용 |
|:--------|:----------------------|
| [Ramp는 에이전트가 작성한 변경 사항을 어떻게 테스트하는가](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation) | Ramp의 Testo는 PR 설명과 diff를 바탕으로 테스트 계획을 세웁니다. 스테이징에서 탐색적 테스트를 실행한 뒤 발견한 문제를 스크린샷이나 영상과 함께 보고합니다. PR별 테스트와 함께 기존 회귀 테스트도 계속 운영합니다. |
| [Varun Mohan이 말하는 검증하기 쉬운 코드베이스](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/) | Antigravity 책임자는 빠르고 결과가 일정한 테스트, 수정에 도움이 되는 컴파일러와 린터 출력, 격리된 테스트 환경을 마련하라고 권합니다. Antigravity의 `/swarm`에서는 실행 에이전트가 각자 작업 공간을 쓰고, 검증 에이전트가 테스트를 실행하고 diff를 확인합니다. |
| [Messages API의 Rust 마이그레이션](https://www.anthropic.com/research/migrating-api-to-rust) | Anthropic은 동일한 모델 응답을 기존 구현과 새 구현에 재생해 단계별 결과를 비교했습니다. 에이전트는 불일치의 특징을 담은 지문을 바탕으로 샌드박스에서 문제를 재현합니다. 검토를 거친 수정은 미러링한 운영 트래픽으로 다시 검증합니다. |
| [코드 검증에 관한 Satya Nadella의 견해](https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes) | Gergely Orosz와의 대화에서 Nadella는 코드를 독립적으로 검증하고 하네스, 메모리, 모델을 교체할 수 있게 유지해야 한다고 주장합니다. |
| [의사결정 모델과 인간의 통제에 관한 Thariq Shihipar의 견해](https://latent.space/p/the_revolution_vs_the_renaissance_thariq_shihipar_openai/) | 디자이너가 매개변수를 직접 편집할 수 있는 게임 프로토타입을 보여줍니다. 디자이너가 정의한 행동 중 하나를 모델이 고르는 방식을 설명합니다. |
| [Marco Kotrotsos의 “Claude Code 내부 구현” 15부작](https://kotrotsos.medium.com/claude-code-internals-part-1-high-level-architecture-9881c68c799f) | 소스 유출 전 가장 체계적인 분석. 아키텍처, 에이전트 루프, 권한, 하위 에이전트, MCP, 텔레메트리. |
| [Alex Kim의 “Claude Code 소스 유출”](https://alex000kim.com/posts/2026-03-31-claude-code-source-leak/) | 증류 방지 메커니즘, 사용자 불만 감지, Undercover Mode, 하루 약 25만 건의 불필요한 API 호출. |
| [Haseeb Qureshi의 에이전트 간 아키텍처 비교](https://gist.github.com/Haseeb-Qureshi/2213cc0487ea71d62572a645d7582518) | Claude Code, Codex, Cline, OpenCode를 아키텍처 수준에서 비교합니다. |
| [George Sung의 “Claude Code의 LLM 트래픽 추적”](https://medium.com/@georgesung/tracing-claude-codes-llm-traffic-agentic-loop-sub-agents-tool-use-prompts-7796941806f5) | 전체 시스템 프롬프트와 API 로그. Opus와 Haiku를 함께 쓰는 것을 발견했습니다. |
| [Agiflow의 “프롬프트 보강 역공학”](https://agiflow.io/blog/claude-code-internals-reverse-engineering-prompt-augmentation/) | 실제 네트워크 추적으로 확인한 프롬프트 보강 메커니즘 5개. |
| [Engineer's Codex의 “유출 소스 코드 들여다보기”](https://read.engineerscodex.com/p/diving-into-claude-codes-source-code) | 모듈식 시스템 프롬프트, 도구 약 40개, 방대한 쿼리·도구 하위 시스템, 증류 방지. |
| [MindStudio의 “3계층 메모리 아키텍처”](https://www.mindstudio.ai/blog/claude-code-source-leak-memory-architecture) | 컨텍스트 내 메모리, MEMORY.md의 포인터 색인, CLAUDE.md의 정적 설정을 설명합니다. 메모리를 중점적으로 다루는 자료로는 가장 충실합니다. |
| [WaveSpeed의 “Claude Code 아키텍처, 유출 소스 심층 분석”](https://wavespeed.ai/blog/posts/claude-code-architecture-leaked-source-deep-dive/) | 51만 2천 줄의 TypeScript 소스를 심층 분석하며, 컨텍스트 압축과 증류 방지를 다룹니다. |
| [Zain Hasan의 “Claude Code 내부 아키텍처 심층 분석”](https://zainhas.github.io/blog/2026/inside-claude-code-architecture/) | 계층형 아키텍처, 5개 진입 모드, 다중 에이전트 동작 해설. |
| [Addy Osmani의 “에이전트 하네스 엔지니어링”](https://addyosmani.com/blog/agent-harness-engineering/) | 파일시스템·Git 상태, 샌드박스, AGENTS.md 메모리, 압축, 계획 루프, 훅을 기본 요소로 갖는 분야로 설명합니다. Claude Code를 성숙한 대표 사례로 듭니다. |
| [Addy Osmani의 “루프 엔지니어링”](https://addyosmani.com/blog/loop-engineering/) | 에이전트에 반복해서 프롬프트를 보내는 루프를 구축한 실무자의 설명. 자동화, 워크트리, 스킬, 커넥터, 하위 에이전트, 영속적인 진행 기록을 다룹니다. 논문의 하네스 분석을 보완합니다. |
| [Armin Ronacher의 “다가오는 루프”](https://lucumr.pocoo.org/2026/6/23/the-coming-loop/) | 에이전트 루프(한 번의 실행 안에서 이루어지는 도구 호출)와 하네스 루프(다시 실행할 때마다 에이전트에 프롬프트를 보내는 시스템)를 구분합니다. Ronacher는 루프가 코드 이식, 성능 조정, 보안 버그 탐색에는 효과적이지만 남기는 코드가 더 방어적이고 유지보수하기 어려워지는 경향이 있으므로, 사람이 코드를 읽고 남길 부분을 결정해야 한다고 봅니다. |
| [LangChain의 “루프 엔지니어링의 기술”](https://www.langchain.com/blog/the-art-of-loop-engineering) | 에이전트를 둘러싼 네 루프를 설명합니다. 에이전트 루프, 출력에 점수를 매기고 재시도하는 검증 루프, 외부 이벤트로 에이전트를 시작하는 이벤트 기반 루프, 운영 추적을 읽고 하네스 자체를 개선하는 힐클라이밍 루프입니다. 부가가치의 대부분이 모델 자체보다 이러한 루프에서 나온다는 주장입니다. |
| [Andrej Karpathy의 “Sequoia Ascent 2026”](https://karpathy.bearblog.dev/sequoia-ascent-2026/) | 사람이 코드를 직접 쓰는 역할에서 조정과 검증을 맡는 역할로 이동하는 “에이전트 엔지니어링”을 제안합니다. “LLM과 강화학습은 검증할 수 있는 일을 자동화한다”, “생각은 맡길 수 있지만 이해까지 맡길 수는 없다”라고 설명합니다. |
| [Lilian Weng의 “자기 개선을 위한 하네스 엔지니어링”](https://lilianweng.github.io/posts/2026-07-04-harness/) | 하네스를 “기반 모델을 둘러싸고 실행을 조정하는 시스템으로, 모델의 추론과 계획, 도구 호출과 행동, 컨텍스트 인식과 관리, 산출물 저장, 결과 평가 방식을 정한다”고 정의합니다. 단기적으로 재귀적 자기 개선은 모델 가중치의 자체 변경에 앞서 코딩 에이전트가 하네스 자체를 발전시키는 데서 시작한다고 봅니다. 설계 패턴, 하네스 최적화, 진화 탐색, 가중치와의 공동 최적화를 다룹니다. |
| [Armin Ronacher의 “더 나은 모델, 더 나빠진 도구”](https://lucumr.pocoo.org/2026/7/4/better-models-worse-tools/) | 하네스도 모델에 영향을 미친다는 매우 뚜렷한 사례입니다. Opus 4.8과 Sonnet 5는 스키마에 없는 `requireUnique`, `oldText2` 같은 필드를 지어내지만 나머지 페이로드는 바이트 단위로 정확합니다. Ronacher는 모델이 Claude Code의 관대한 하네스에서 학습되었고, 하네스가 알 수 없는 키를 버리고 매개변수 별칭을 받아 잘못된 호출을 조용히 고쳐 주었기 때문에 조금 어긋난 호출도 보상을 받았다고 해석합니다. 도구 스키마의 설계는 모델의 행동에 영향을 줍니다. |
| [Addy Osmani의 “에이전트 자율성 수준”](https://addyosmani.com/blog/agentic-autonomy-levels/) | 한 에이전트가 얼마나 독립적으로 실행하는지(자율성)와 여러 에이전트가 어떻게 협력하는지(오케스트레이션)를 구분합니다. 목표, 범위, 제외할 목표, 도구와 권한, 중단 조건, 제출할 증거, 판단을 넘길 경로, 예산을 정하는 실행 전 계약을 제안합니다. 이는 Claude Code의 실행 중 수시 승인 요청을 대체할 수 있는 구조화된 방식입니다. |
| [Geoffrey Litt의 “이해가 새로운 병목이다”](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck) | 에이전트가 자체 검증에 능숙해지면서 정확성 검사보다 사람이 변경을 이해하는 일이 희소해집니다. Litt는 인터페이스가 변경 사항을 보여 주는 데서 그치지 않고 사용자의 이해를 도와야 한다고 주장합니다. 설명을 포함한 diff, 변경을 단계별로 살펴보는 작은 상호작용 환경, 팀이 공통 이해를 형성하는 공유 공간을 제안합니다. 하네스가 사람에게 어떤 통제 수단을 제공해야 하는지에 관한 글입니다. |
| [Haseeb Qureshi의 “Claude Code 소스 내부”](https://gist.github.com/Haseeb-Qureshi/d0dc36844c19d26303ce09b42e7188c1) | React/Ink UI, 네 가지 압축 전략, 동적 프롬프트 경계 시스템 등 핵심 모듈을 분석합니다. |
| [Han HELOIR YAN의 “아무도 아키텍처는 분석하지 않았다”](https://medium.com/data-science-collective/everyone-analyzed-claude-codes-features-nobody-analyzed-its-architecture-1173470ab622) | “경쟁 우위는 하네스에서 나온다.” 이 논문이 자세히 전개하는 논지를 일찍 제시한 글입니다. |
| [Marco Kotrotsos의 “8부, 권한 시스템”](https://kotrotsos.medium.com/claude-code-internals-part-8-the-permission-system-624bd7bb66b7) | 내부 구현 시리즈에서 권한을 다룬 편. 소스 유출 전에 승인 경로를 가장 가깝게 재구성한 자료입니다. |
| [Vincent Qiao의 “권한 시스템 심층 분석”](https://blog.vincentqiao.com/en/posts/claude-code-settings-permissions/) | 실제로 권한 규칙을 작성하고 적용할 때 설정이 어떻게 동작하는지 단계별로 설명합니다. |
| [ClaudeCodeCamp의 “프롬프트 캐싱은 실제로 어떻게 동작하는가”](https://www.claudecodecamp.com/p/how-prompt-caching-actually-works-in-claude-code) | Claude Code의 캐시 동작을 명확하게 설명하는 실무 자료입니다. 대부분의 압축 설계는 이 캐시 동작을 고려해야 합니다. |
| [Gigi Sayfan의 “MCP의 가능성”](https://medium.com/@the.gigi/claude-code-deep-dive-mcp-unleashed-0c7692f9c2c2) | 전송 방식, 서버 수명 주기, 외부 도구가 노출되는 과정을 포함한 MCP 통합 경로의 심층 분석. |
| [DEV Community의 “Rust 재구현으로 보는 아키텍처”](https://dev.to/brooks_wilson_36fbefbbae4/claude-code-architecture-explained-agent-loop-tool-system-and-permission-model-rust-rewrite-41b2) | Rust 재구현을 통해 아키텍처를 살펴보고 도구 모음을 3계층 구조로 설명합니다. |
| [Reid Barber의 “Claude Code 역공학”](https://www.reidbarber.com/blog/reverse-engineering-claude-code) | 가장 이른 분석 중 하나(2025년 중반)로, REPL 아키텍처와 초기 도구 모음을 다룹니다. |
| [Kir Shatrov의 “Claude Code 역공학”](https://kirshatrov.com/posts/claude-code-internals) | mitmproxy로 API 트래픽을 가로채고, LLM 소요 시간과 비용을 포함해 한 번의 실험을 처음부터 끝까지 측정해 보고했습니다. |
| [Sabrina Ramonov의 “하위 에이전트를 이용한 역공학”](https://www.sabrina.dev/p/reverse-engineering-claude-code-using) | 사용자 지정 하위 에이전트인 File Splitter와 Structure Analyzer를 만들어 축소된 번들을 역공학하는 방법을 보여줍니다. |
| [Simon Willison의 “자동 모드가 이제 기본값이다”](https://simonwillison.net/2026/Aug/8/auto-mode/) | Anthropic의 자동 모드 기본값 발표를 독립적으로 검토한 글. 피로한 검토자가 위험 명령을 13.6%, 분류기가 89% 잡았다는 비교에는 우발적인 피해와 의도적인 프롬프트 주입이 섞여 있다고 지적합니다. 분류기가 프롬프트 주입을 안정적으로 막을 수 없으므로, 지속 가능한 대책은 민감한 데이터와 고위험 도구를 에이전트에 제공하지 않는 것이라고 봅니다. 위 공식 자료 목록의 발표를 비판적으로 보완합니다. |
| [Birgitta Böckeler의 “에이전트 루프의 TDD는 형식인가, 실질적 가치가 있는가?”](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html) | 에이전트 주도 TDD를 실험한 결과, 나중에 테스트를 작성하는 방식보다 토큰을 대략 3~8배 더 쓰고도 설계가 개선되지 않았습니다. 에이전트는 인간에게 TDD가 효과를 내는 심리적 이점을 얻지 못한다는 설명입니다. 에이전트에 체감할 수 없는 절차를 강제하기보다 변이 테스트와 정적 분석 같은 결과 지표로 평가하라고 권합니다. |
| [“Opus 5는 왜 함께 작업하기 더 어렵게 느껴질까?”](https://mun-logadan.github.io/why-does-opus-5-feel-worse/) | 벤치마크의 보상 구조에서 하네스에 영향을 주는 실패 요인을 찾습니다. 벤치마크에 맞춘 최적화는 모호할 때 확인 질문을 하는 것보다 과감하게 추측해 대체로 맞히는 에이전트에 보상을 줍니다. 결과가 중요하고 모호성이 큰 작업에는 확인이 필요합니다. 에이전트 루프에서 자율성과 사용자 확인 사이의 균형을 다룬 글로 널리 공유되었습니다. |
| [Florian Herrengt의 “AI가 소프트웨어 엔지니어링의 중산층을 없애고 있는가?”](https://blog.florianherrengt.com/ai-removing-middle-class-software-engineering.html) | AI로 코드 작성은 빨라졌지만 이해 속도에는 같은 변화가 없었습니다. 그 결과 코드 검토량이 제약이 되고, 판단할 수 있는 엔지니어에게 검토 부담이 옮겨갑니다. 앞서 루프 엔지니어링 글에서 다룬 검토 병목을 노동시장 관점에서 봅니다. |
| [Steve Yegge의 “앞으로 다가올 모습”](https://yegge.ai/essays/the-shape-of-things-to-come/) | 에이전트 하네스 아키텍처가 루프, 그래프, 이슈 추적기로 수렴하고, 순차적인 CI/CD는 에이전트 규모에서 버티기 어렵다고 주장하며 일괄 처리와 스웜 진단 모델을 제안합니다. 하네스는 코드베이스에 맞춰야 하므로 재사용 가능한 외부 프레임워크보다 내부 맞춤형이 낫다고 봅니다. 실무자의 관점에서 하네스의 방향을 짚습니다. |

<a id="cross-vendor-code-agent-engineering"></a>

### 여러 업체의 코딩 에이전트 엔지니어링

코딩 에이전트 개발팀이 공개한 릴리스 노트, 제품 발표, 기술 글입니다.

| 자료 | 제공 업체 | 주요 내용 |
|:---------|:-------|:---------------|
| [Codex CLI 0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0) | OpenAI | `codex exec`는 구성된 승인 설정을 유지하고, 재개하거나 포크할 때 저장된 정책과 검토자를 이어받으며, 사람의 승인이 필요한 요청은 거절합니다. 읽기 전용 채팅은 여러 번 재개해도 읽기 전용으로 남습니다. 훅이 도구 입력을 다시 쓰면 Guardian이 해당 호출을 다시 검토하고 이전 위험 점수를 버립니다. |
| [Grok Build의 멀티플레이어 에이전트](https://cursor.com/changelog/multiplayer-slack) | Cursor | Slack, Teams, Linear, GitHub, Jira에서 시작한 에이전트는 팀 서비스 계정으로 실행됩니다. 에이전트는 현재 자신에게 지시를 내리는 팀원의 자격 증명으로 동작하며, 승인 요청은 그 팀원에게만 비공개로 전달됩니다. 공유 에이전트는 더 이상 개인 비밀 정보, 파일, 스킬을 불러오지 않습니다. |
| [Copilot Fusion](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) | GitHub | Fusion은 턴마다 단일 모델, 읽기 전용 판정자가 확인하는 더 저렴한 모델, 다른 모델 계열의 비평자가 검토하는 초안 중 하나를 고릅니다. 루트 모델 하나가 대화를 유지하므로 프롬프트 캐시를 계속 활용할 수 있습니다. 라우팅 테이블은 버전이 관리되는 파일이어서 코드를 고치지 않고도 규칙 변경을 배포하고 롤백할 수 있습니다. |
| [Antigravity의 자율 코드베이스 최적화](https://antigravity.google/blog/autonomous-codebase-optimization-with-teamwork/) | Google | 작업자 에이전트가 빠른 대리 벤치마크를 만들고 이를 기준으로 최적화합니다. 별도의 평가기는 허용 목록에 있는 파일만 깨끗한 기준선 브랜치에 복사하고, diff에 벤치마크를 속이는 변경이 있는지 확인한 뒤 실제 점수를 추가 전용 원장에 기록합니다. Google은 처음에 유효했던 대리 벤치마크의 40% 이상이 코드가 바뀌면서 어긋났다고 보고합니다. |
| [Strands: 요약 중에도 현재 요청 유지](https://github.com/strands-agents/harness-sdk/pull/6611) | AWS | Python SDK에서 루프 중간에 요약할 때 현재 턴을 시작한 사용자 메시지를 더 이상 요약에 합치지 않습니다. 요약 지시문도 요약에 넣지 않습니다. 이전에는 요약에 들어간 지시문의 STOP을 일부 모델이 사용자의 중지 요청으로 읽었습니다. |
| [Codex CLI 0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0) | OpenAI | 지원되는 동기 명령 및 MCP `PreToolUse` 훅에 `onFailure: block`을 설정하면 검사가 실패했을 때 도구 실행을 차단할 수 있습니다. 설정을 다시 불러오거나 로그인 상태가 바뀌면 실행 중인 스레드에도 새 승인 요건이 적용됩니다. |
| [Copilot 코드 리뷰의 내부 설계](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) | GitHub | 여러 리뷰 에이전트가 각자 문제를 찾습니다. Lite는 중복 항목을 합치고 최소 득표수로 걸러 냅니다. Balanced와 Max는 별도 에이전트가 관련 코드를 읽고 지적 사항을 확인합니다. |
| [Cursor, Grok Build로 이름 변경](https://grok.com/news/cursor-is-now-grok-build) | SpaceXSI | 새로 만든 Agents Window가 공개 베타에 들어갔습니다. 터미널 UI는 Cursor의 하네스를 사용하며 Claude Code와 Codex 세션을 이어서 실행할 수 있습니다. 모바일에서 노트북의 세션을 조작해도 명령과 테스트는 노트북에서 실행됩니다. |
| [에이전트형 AI의 아키텍처 구성 요소 고르기](https://docs.cloud.google.com/architecture/choose-agentic-ai-architecture-components) | Google Cloud | 에이전트와 모델 런타임, 도구, 메모리, 거버넌스에 대한 결정을 나눕니다. 11월 업데이트는 ADK 워크플로, 스킬, 제어에 관한 지침을 확대합니다. |
| [연구 가속화와 고르지 않은 성능 경계](https://openai.com/index/research-acceleration-jagged-frontier/) | OpenAI | OpenAI의 추정에 따르면 에이전트는 추론·모델 서빙 코드를 작성할 때보다 모델 학습 실행을 모니터링할 때 사람의 개입 없이 성공한 비율이 더 높았습니다. 시간이 지나면서 작업 선정도 바뀌었습니다. |
| [개인 에이전트의 시간 인식과 비동기 입력](https://developers.openai.com/blog/time-awareness-and-async-input-for-personal-agents) | OpenAI | Agents API 예제에서 에이전트는 사용자가 질문을 검토하는 동안 조사를 계속합니다. 기한까지 답변이 없으면 앱이 저장한 브리핑을 전달할 수 있습니다. |
| [비동기로 전환하는 에이전트](https://www.langchain.com/blog/agents-are-going-async) | LangChain | Deep Agents는 오케스트레이터가 응답 가능한 상태에서 하위 에이전트를 백그라운드로 실행할 수 있습니다. 후속 지침은 실행 중인 작업을 중단하거나 대기열에 들어갈 수 있습니다. 오케스트레이터가 승인을 기다리는 동안 결과도 대기합니다. |
| [Deep Agents의 브라우저 사용을 최적화한 방법](https://www.langchain.com/blog/how-we-optimized-browser-use-for-deep-agents) | LangChain | 실제 사이트 작업에서 브라우저 도구 모음 7개를 비교한 뒤 추적 기록과 평가를 바탕으로 도구를 조정합니다. 결과는 선택한 작업, 모델, 채점기에 따라 달라집니다. |
| [한 번 만들고 모든 에이전트에서 실행하기](https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/) | GitHub | 스킬 지침을 한 벌만 관리합니다. 패키징 스크립트가 각 클라이언트에 필요한 파일을 생성합니다. |
| [Agent Package Manager용 Dependabot 버전 업데이트](https://github.blog/changelog/2026-11-03-dependabot-version-updates-support-agent-package-manager/) | GitHub | `apm.yml`에 있는 지원 대상 Git 의존성의 업데이트 PR을 열고 잠금 파일이 있으면 갱신합니다. 이 통합은 버전 업데이트를 지원하며 보안 업데이트는 지원하지 않습니다. |
| [SkillSpector](https://github.com/NVIDIA/SkillSpector) | NVIDIA | 스킬 번들을 검사해 보안 문제를 찾습니다. [11월 4일 릴리스](https://github.com/NVIDIA/SkillSpector/releases/tag/v2.13.4)는 소스 검사와 제한된 범위의 파싱을 개선합니다. 발견 사항과 검사 범위를 함께 검토해야 하며, 결과가 깨끗하다는 사실만으로 스킬의 안전성을 입증할 수는 없습니다. |
| [오픈소스로 공개된 Kitesurf](https://blog.cloudflare.com/kitesurf-open-source/) | Cloudflare | Apache 2.0으로 공개한 에이전트용 실험 브라우저 엔진. CDP를 지원하며 로컬이나 Workers에서 실행할 수 있습니다. 프로젝트는 계속 활발히 개발 중입니다. |
| [선제적으로 움직이는 에이전트를 만들며 배운 점](https://www.langchain.com/blog/what-weve-learned-building-proactive-agents) | LangChain | 내부 에이전트 두 개를 예로 들어 이벤트·일정 트리거, 피드백 기반 메모리, 메모리 만료를 설명합니다. 사례는 운영 경험을 바탕으로 하며 통제된 비교 실험은 없었습니다. |
| [Deep Agents의 스킬 개편](https://www.langchain.com/blog/revamping-skills-in-deep-agents) | LangChain | 에이전트가 스킬을 읽은 뒤 Deep Agents가 해당 스킬에 연결된 도구 스키마를 노출합니다. 앱은 지정한 스킬 지침을 미리 로드하고 스킬 목록을 명시적으로 새로고침할 수 있습니다. 동적 도구 업데이트를 지원하는 모델에서만 도구를 추가할 때 프롬프트 캐시가 보존됩니다. [날짜별 변경 사항](../../docs/agent-design-space-source-notes.md#source-deepagents-skills-2026-10)을 참고하세요. |
| [하네스에 모델 라우터를 만드는 방법](https://www.langchain.com/blog/how-to-build-a-model-router-in-the-harness) | LangChain | 관찰한 작업 유형과 모델 등급을 이용해 Open SWE 스레드를 라우팅합니다. 운영 환경 A/B 테스트로 비용과 병합된 PR을 측정합니다. 초기 라우터는 스레드마다 모델을 한 번 고릅니다. 비용이 줄고 병합률에 유의한 차이가 없더라도 품질이 같다고 입증되지는 않습니다. |
| [GPT-6 제품군으로 소프트웨어 유지보수하기](https://developers.openai.com/blog/maintaining-software-with-the-gpt-6-family) | OpenAI | 실제 구성, 텔레메트리, 검토 피드백을 사용해 유지보수 제안을 확인합니다. 받아들인 제안과 모델 비용을 비교합니다. 동일한 저장소 스냅샷에서 동일한 프롬프트를 다시 실행하여 지침 변경도 검증합니다. |
| [20만 줄의 Python 코드베이스를 하룻밤에 최적화하기](https://developers.googleblog.com/en/optimizing-a-200000-line-python-codebase-overnight-with-gemini-4-argon/) | Google | 저장소 스킬과 영속적인 목표를 사용한 ADK 최적화 실행을 보고합니다. 유지보수 담당자가 제안 6개 중 2개를 받아들였습니다. 거부한 아이디어와 호환성 검사도 기록합니다. 실행 간 변경 사항이 여러 가지여서 스킬만의 효과는 확인할 수 없습니다. |
| [Codex v0.153.4](https://github.com/openai/codex/releases/tag/rust-v0.153.4) | OpenAI | 요약 기반 압축, 실험적 컨텍스트 창 관리, 세션 간 메모리를 버전 기준으로 비교합니다. [출처 노트](../../docs/agent-design-space-source-notes.md#source-codex-memory)는 활성화 조건, 수명, 후속 모델 지원 검사를 구분해 설명합니다. |
| [Deep Agents, LangChain, LangGraph의 비교](https://www.langchain.com/blog/deep-agents-vs-langchain-vs-langgraph) | LangChain | 하네스와 프레임워크, 런타임이 어떻게 결합되는지 설명합니다. 그래프 안에서 에이전트 루프를 실행하고 사용자 지정 그래프를 하위 에이전트로 노출할 수 있습니다. 2026년 8월 6일 공개된 자료로, 가이드의 추론 위치 결정을 살펴볼 때 참고할 수 있습니다. |
| [클라우드 에이전트와 Cursor 하네스 개선](https://cursor.com/changelog/08-19-26), [자체 호스팅 머신](https://cursor.com/changelog/self-hosted-machines), [Projects](https://cursor.com/changelog/projects) | Cursor | 8월 19일 업데이트는 이벤트 구독, 영속적인 목표, 별도 머신의 하위 에이전트를 추가합니다. 9월 2일 업데이트는 이름이 지정된 작업자 풀 간 스케줄링을 추가합니다. 두 업데이트는 목표, 세션, 실행 머신의 수명을 별도로 관리해야 하는 이유를 보여줍니다. 발표 자료로는 이벤트와 결과가 정확히 한 번 전달되는지 확인할 수 없습니다. Projects는 9월 10일 베타에 들어갔습니다. 클라우드 조정자가 작업을 계획하고 구현을 위임하며 사용자 검토용 결과를 반환합니다. 프로젝트는 클라우드와 로컬 에이전트 사이에서 파일 집합을 동기화합니다. |
| [Agents API 소개](https://openai.com/index/introducing-the-agents-api/), [Agents API의 컴퓨터 사용](https://developers.openai.com/api/docs/guides/agents-api/tools/computer-use) | OpenAI | 9월 10일 공개 베타에서 Codex 하네스를 관리형 서비스로 제공합니다. 애플리케이션이 도구를 제공하고 실행 환경을 선택합니다. OpenAI는 에이전트 루프를 실행하고 세션, 컨텍스트, 복구를 관리합니다. 9월 29일에는 OpenAI 호스팅 환경에서 브라우저를 실행하는 컴퓨터 사용이 추가되었습니다. 새 웹사이트 오리진마다 환경의 네트워크 정책과 별도로 사용자의 승인이 필요하고, 오리진 승인이 개별 행동의 승인을 뜻하지는 않습니다. 로그인 입력값은 모델 입력과 세션 이력에 남지 않는 전용 이벤트로 전달되며, 로그인 요청은 주 에이전트만 할 수 있습니다. |
| [Mastra Factory 베타](https://mastra.ai/blog/announcing-mastra-factory-beta) | Mastra | 9월 8일 베타에 들어갔습니다. 현재 문서는 단계 전환, 진입·종료 행동, 전환 승인을 별도로 다룹니다. PR 검토와 작업 완료도 따로 추적합니다. |
| [GPT-6 Astra에 맞춰 스킬과 프롬프트 다시 설계하기](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) | OpenAI | 9월 11일 GPT-6 Astra 지침은 짧은 스킬 설명, 작업에 맞는 문서 참조, 명시적 완료 조건을 권장합니다. 스킬 카탈로그가 크면 Codex가 설명을 줄일 수 있습니다. 예전 지침은 불필요한 작업을 더하거나 조기 종료를 일으킬 수 있습니다. |
| [관리형 마켓플레이스 업데이트](https://github.blog/changelog/2026-08-26-enterprise-managed-settings-now-support-autoupdate-for-plugin-marketplaces/), [앱과 CLI의 콘텐츠 제외](https://github.blog/changelog/2026-09-02-content-exclusions-generally-available-in-copilot-app-and-cli/), [관리형 작업 권한](https://github.blog/changelog/2026-09-09-enterprise-managed-permissions-for-github-copilot-agent-operations/) | GitHub | 플러그인 마켓플레이스 업데이트 제어와 Business/Enterprise 앱·CLI 사용자의 컨텍스트 제외 제어를 추가합니다. 두 제어의 적용 범위는 다릅니다. 콘텐츠 제외는 클라이언트와 입력 경로에 따라 제한되며 일반적인 파일시스템 샌드박스 기능은 제공하지 않습니다. 관리형 작업 권한은 9월 9일 Business/Enterprise 앱, CLI, VS Code Agent Host 세션에 정식 출시되었습니다. 규칙은 거부 > 승인 요청 > 허용 순이며, 선언한 허용 목록의 교집합을 사용합니다. 관리형 승인 요청마다 새 승인이 필요합니다. |
| [로컬 샌드박싱](https://github.blog/changelog/2026-09-23-local-sandboxing-in-the-github-copilot-app/), [기본 활성화](https://github.blog/changelog/2026-09-24-default-enablement-of-copilot-features-for-copilot-business-and-enterprise/), [컴퓨터 사용](https://github.blog/changelog/2026-10-01-github-copilot-can-now-interact-with-desktop-apps/) | GitHub | 9월 23일부터 공개 프리뷰를 제공합니다. Copilot 앱은 프로젝트별 파일, 네트워크, Git 또는 GitHub CLI 자격 증명을 샌드박스에 격리할 수 있습니다. Enterprise 설정은 실제 적용 정책을 강화할 수 있으며, 운영체제가 정책을 집행할 수 없으면 샌드박스 셸이 실패합니다. Copilot Business와 Enterprise의 9월 24일 정책은 10월 22일부터 적용됩니다. 관리자는 MCP 서버 정책을 포함해 아직 구성하지 않은 정식 출시 기능(현재와 향후 기능)의 기본값을 활성화, 비활성화 또는 조직에 위임 중에서 정할 수 있습니다. 명시적으로 정한 값은 유지됩니다. 컴퓨터 사용은 10월 1일부터 공개 프리뷰이며, 각 앱을 제어하기 전에 승인을 요청하고 검토 가능한 항상 허용 목록을 유지합니다. |
| [autofix의 Copilot Memory](https://github.blog/changelog/2026-09-25-agentic-autofix-now-uses-copilot-memory), [Copilot Memory 소개](https://docs.github.com/en/copilot/concepts/agents/copilot-memory) | GitHub | 9월 25일 공개 프리뷰부터 에이전트형 autofix는 보안 알림을 수정할 때 Copilot Memory를 읽고 다른 Copilot 기능에서도 쓸 수 있는 수정 패턴을 저장합니다. 저장소 관련 사실은 근거 코드를 인용하고 사용 전 현재 브랜치에서 확인합니다. 쓰기 권한이 있는 사용자의 정보만 기록하고 해당 저장소 안에서만 사용합니다. |
| [Rollouts](https://cursor.com/changelog/rollouts-and-security-reviewer) | Cursor | Teams와 Enterprise에 9월 23일 추가된 Rollouts는 병합 이후까지 검토를 이어 갑니다. PR을 열면 위험, 의도한 효과, 확인할 신호, 빠진 계측 항목으로 구성된 모니터링 계획을 게시하고 작성자가 이를 편집할 수 있습니다. 배포할 때마다 환경별로 정상, 회귀, 판단 불가 중 하나를 보고합니다. 회귀가 발생하면 구성에 따라 검토용 되돌리기 PR을 열거나 에이전트에게 발견 사항을 전달할 수 있습니다. 병합과 롤백은 별도의 조치가 필요합니다. |
| [더 긴 에이전트 실행을 위한 토큰 효율 개선](https://cursor.com/blog/improved-token-efficiency) | Cursor | 9월 23일, Cursor는 사용자 기반 A/B 테스트로 하네스 변경을 조정했으며 에이전트 품질을 낮추지 않고 사용자 토큰 비용을 7% 줄였다고 보고했습니다. 모델 성능이 좋아지면서 시스템 프롬프트의 약 66%를 삭제하고, 드물게 쓰는 내장 도구는 필요할 때 불러오며, 요청에서 거의 변하지 않는 부분 뒤에 캐시 중단점을 배치했습니다. 새 모델이 학습 과정에서 하위 에이전트 사용 패턴을 습득했으므로 이를 장려하던 지침도 제거했습니다. 수치는 업체 자체 보고이며 자세한 평가 방법은 공개되지 않았습니다. |
| [Copilot CLI와 Copilot 앱의 동적 워크플로](https://github.blog/changelog/2026-10-01-dynamic-workflows-in-copilot-cli-and-the-copilot-app), [개념](https://docs.github.com/en/copilot/concepts/agents/dynamic-workflows) | GitHub | 10월 1일부터 Copilot CLI, Copilot 앱, Copilot SDK에서 공개 프리뷰를 제공합니다. 워크플로는 단계, 에이전트의 참여 시점, 결과 사용 방식을 정하는 코드입니다. 동시 에이전트 수, 총 에이전트 수, 실제 실행 시간, 대략적인 AI 크레딧에 제한이 있습니다. 동시 실행 상한에 닿으면 새 에이전트가 대기합니다. 다른 제한에 닿으면 실행을 멈추지만 재개할 수 있도록 상태와 저장된 결과를 유지하며, 상한을 높여도 중지 전 사용량이 합산됩니다. 재개하면 완료된 단계와 하위 에이전트의 저장된 결과를 재사용할 수 있으며 미저장 작업은 다시 실행해야 할 수 있습니다. 워크플로의 하위 에이전트가 세션 권한을 상속하므로 한 하위 에이전트에 세션이 끝날 때까지 부여한 권한은 다른 하위 에이전트에도 적용됩니다. |
| [하네스 엔지니어링, 에이전트 중심 환경에서 Codex 활용하기](https://openai.com/index/harness-engineering/) | OpenAI | 하네스를 에이전트의 신뢰성을 높이는 제약, 피드백 루프, 문서로 설명합니다. 사람이 직접 작성한 코드가 거의 없는 약 100만 줄 규모의 베타를 보고합니다. |
| [Codex 0.147.0](https://github.com/openai/codex/releases/tag/rust-v0.147.0) | OpenAI | 여러 환경에서 쓸 수 있는 Agent Plugins를 로컬, 개인, 워크스페이스, 원격 출처를 아우르는 카탈로그에 통합합니다. `--approve-for-me`, 2026-07-28 MCP 프로토콜의 선택적 지원, 원격 압축, 대화 기록 섹션, Cursor 관리 스킬과 Claude/Cursor 대화 가져오기를 추가합니다. 보안 경계도 강화했습니다. 익숙하지 않은 로컬 프로젝트에는 명시적 신뢰 승인이 필요하고, Bearer 토큰은 기록과 재생에서 가리며, 플러그인 정책 업데이트가 실패하면 네트워크 접근을 차단합니다. Codex [0.157.0](https://github.com/openai/codex/releases/tag/rust-v0.157.0)(9월 25일)은 리디렉션 및 진행 중인 HTTP와 WebSocket 트래픽에도 네트워크 제한을 적용하며, 정책 변경으로 접근을 취소하면 연결을 닫습니다. Codex [0.156.0](https://github.com/openai/codex/releases/tag/rust-v0.156.0)(9월 22일)은 모델에 요청을 보낼 때마다 전역 지침을 다시 읽으므로 실행 중인 세션에도 편집한 전역 AGENTS.md를 적용합니다. 저장소 지침은 환경이나 신뢰 수준이 바뀔 때만 다시 읽습니다. Codex [0.158.0](https://github.com/openai/codex/releases/tag/rust-v0.158.0)~[0.162.0](https://github.com/openai/codex/releases/tag/rust-v0.162.0)(9월 28일~10월 8일)은 승인 범위를 더 좁힙니다. 승인된 명령에도 명시적인 파일시스템 거부를 유지하고 쓰기 가능한 루트 아래의 `.aws`도 보호합니다(0.159.0). 파일시스템 권한 상승을 승인하면 쓰기 범위는 넓어지지만 읽기 거부와 네트워크 제한은 유지됩니다. 백그라운드 작업은 시작한 턴의 권한을 유지하고(0.161.0), 세션을 재개하면 저장된 권한을 복원합니다(0.160.0). 선택적으로 활성화하는 Guardian 승인 검토기는 이전 사용자 지침과 인계 컨텍스트를 검색할 수 있고(0.160.0), 관리형 Git 워크트리 도구는 신뢰하는 로컬 프로젝트에서만 작동합니다(0.162.0). [10월 14일 출처 노트](../../docs/agent-design-space-source-notes.md#source-codex-turn-scoped-permissions)를 참고하세요. |
| [Deep Agents v0.7](https://www.langchain.com/blog/deep-agents-v0-7) | LangChain | 기본 시스템 프롬프트와 기본 할 일 미들웨어를 제거하고, 내장 도구 설명을 43% 줄이며, 첫 턴의 기본 입력 토큰을 약 6천 개에서 2천 개로 줄였습니다. 보고된 다중 모델 평가에서는 전체 보상이 통계적으로 뚜렷하게 낮아지지 않았습니다. 할 일 계획이 유용한 경우를 설명하고, 요약 임곗값, 검색 결과 잘라내기, 파일 페이지 분할을 하네스 제어로 제공합니다. 위 Anthropic의 컨텍스트 엔지니어링 글과 달리 여러 모델 백엔드에서 변경을 테스트합니다. |
| [에이전트와 코딩할 때의 모범 사례](https://cursor.com/blog/agent-best-practices) | Cursor | 에이전트 하네스를 지침, 도구, 모델의 세 요소로 설명하며 모델별로 이 요소를 조정합니다. |
| [Google Antigravity로 개발하기](https://developers.googleblog.com/build-with-google-antigravity-our-new-agentic-development-platform/) | Google | 에이전트 중심 플랫폼. Manager 화면에서 비동기 다중 에이전트를 조정하고, 계획·스크린샷·녹화 등 Artifacts를 통해 결과를 검증합니다. |
| [BUILD 2026의 Microsoft Agent Framework, Agent Harness·Hosted Agents·CodeAct](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-at-build-2026-announce/) | Microsoft | 자동 컨텍스트 압축, 파일 기반 메모리, 계획 및 실행 모드, 스킬 검색, 병렬 하위 에이전트, 샌드박스 셸을 갖춘 내장 에이전트 하네스를 추가합니다. CodeAct를 사용하면 모델이 여러 도구 호출을 하나의 Python 프로그램으로 실행하며 매 호출마다 새 Hyperlight 마이크로 VM을 사용합니다. |
| [연구 프리뷰로 공개된 Codex Security](https://openai.com/index/codex-security-now-in-research-preview/) | OpenAI | 프로젝트별 위협 모델을 만든 뒤 샌드박스 검증 환경에서 취약점을 찾고 검증하는 애플리케이션 보안 에이전트입니다. 이후 `@openai/codex-security` CLI 및 TypeScript SDK로 출시되었습니다(2026년 7월 28일 첫 공개). 검증된 접근 권한을 전제로 심층 검사 작업자, Linear 이슈 게시, CI 통합을 추가했습니다. |
| [Agent Harness와 Claw 소개](https://devblogs.microsoft.com/agent-framework/meet-your-agent-harness-and-claw/), [데이터를 안전하게 다루는 방법](https://devblogs.microsoft.com/agent-framework/agent-harness-working-with-your-data-safely/), [하네스 기능 확장](https://devblogs.microsoft.com/agent-framework/agent-harness-scaling-the-claw-or-harness-capabilities/) | Microsoft | 하네스에 관한 네 편의 글입니다. 권한 부여 설계에서는 “이 도구 항상 승인”이나 “이 인수 항상 승인” 같은 상시 규칙이 해당 세션에서만 유지됩니다. Claude Code의 권한 모델과 직접 비교할 수 있는 부분입니다. 기능 확장은 서로 독립적인 네 메커니즘인 스킬, 제한된 Shell, CodeAct, 백그라운드 에이전트로 나눕니다. |
| [Gemini CLI에서 Antigravity CLI로 전환](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) 및 [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) | Google | Google은 2026년 6월 18일 무료 사용자와 Google AI Pro, Ultra 사용자의 Gemini CLI 이용을 종료했습니다. Gemini Code Assist Standard와 Enterprise, Google Cloud, 유료 API 키를 통한 이용은 계속 지원됩니다. Go로 다시 구현한 Antigravity CLI는 Antigravity 2.0 데스크톱 앱과 에이전트 하네스를 공유합니다. 해당 저장소는 릴리스와 예제만 배포합니다. CHANGELOG를 보면 Claude Code와 비슷한 메커니즘이 있습니다. 손자 단계 이상으로 중첩되는 하위 에이전트의 실행 경로 업데이트를 최상위 대화로 재귀 전달하고, 워크스페이스의 `.agents/hooks.json`에서 도구 사용 전 훅이 호출 허용 여부를 결정합니다. 프로젝트마다 `~/.gemini/config/projects/`에 저장소 밖의 권한 설정을 두며 전역 설정보다 우선합니다. |
| [Auto-review로 에이전트 자율성 관리하기](https://cursor.com/blog/agent-autonomy-auto-review) | Cursor | 분류기는 별도의 엔드포인트 없이 에이전트 루프 안에서 실행됩니다. 행동을 차단할 때 상위 에이전트에 이유를 반환하면, 에이전트는 사용자를 방해하지 않고 안전한 대안을 찾는 경우가 많습니다. 행동의 약 4%가 차단되는 반면 사람이 개입하는 채팅은 약 7%입니다. 차단 결과를 다음 행동을 고르는 신호로도 씁니다. |
| [Cursor 맞춤 설정](https://cursor.com/changelog/customize) | Cursor | 플러그인, 스킬, MCP, 하위 에이전트, 규칙, 명령, 훅을 사용자·팀·워크스페이스 범위가 있는 단일 확장 인터페이스로 통합합니다. 다른 공급업체에서도 Claude Code와 거의 같은 확장 지점을 선택한 사례입니다. |
| [장기 작업에서 Codex 활용 극대화하기](https://openai.com/index/codex-maxxing-long-running-work/) | OpenAI | 메모리 저장소는 `AGENTS.md`, `TODO.md`, `projects/`, `people/`을 GitHub에 두고 diff로 메모리를 검토합니다. 메모리는 열어 보고, 편집하고, 변경 사항을 비교하고, 재사용할 수 있어야 한다는 설계 입장을 명시합니다. |
| [Devin Fusion](https://cognition.com/blog/devin-fusion) 및 [에이전트형 MapReduce](https://devin.ai/blog/agentic-map-reduce/), [데스크톱과 CLI에서 사용하는 Fusion](https://cognition.com/blog/local-fusion) | Cognition | Fusion은 흔히 따로 다루는 두 메커니즘을 결합합니다. 분류기가 세션 도중 작업 난이도를 다시 평가하고, 모델 교체 시점은 추가 캐시 미스를 피하도록 컨텍스트 압축과 맞춥니다. MapReduce는 에이전트와 결정론적 연산을 구분해 추론이 필요한 곳에만 에이전트를 두고 나머지는 결정론적으로 처리합니다. Fusion은 9월 11일 Devin Desktop과 CLI에 적용되었습니다. 설계 설명은 작업 설명의 세부 수준, 작업자가 지침에 의문을 제기할 수 있는지 여부, 탐색 역할을 모델 조합별로 다룹니다. |
| [AI SDK 7](https://vercel.com/blog/ai-sdk-7) | Vercel | HarnessAgent는 Claude Code, Codex, Pi를 하나의 API 뒤에서 교체 가능한 백엔드로 다루고 세션을 일시 중지하고 재개할 수 있습니다. WorkflowAgent에서는 도구 호출마다 프로세스를 다시 시작해도 재시도 가능한 영속 단계로 처리합니다. 도구 승인을 HMAC으로 서명해 드물게 논의되는 승인 위조 문제를 해결합니다. |
| [MCP 2026-07-28 명세](https://modelcontextprotocol.io/specification/2026-07-28/changelog) 및 [기업 관리형 권한 부여](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/) | MCP | 프로토콜 수준의 세션과 초기화 핸드셰이크를 제거합니다. 기능 검색은 server/discover를 사용합니다. Multi Round Trip Requests를 통해 하나의 논리적 도구 작업이 입력을 요청하고 여러 요청에 걸쳐 이어질 수 있습니다. 애플리케이션 상태와 이어서 실행하는 데 필요한 상태는 책임 주체가 여전히 필요합니다. Roots, sampling, logging은 폐기 예정이며 Tasks는 확장으로 옮깁니다. 기업 관리형 권한 부여는 별도 조직 수준 제어를 제공합니다. |
| [Droid Shield 2.0](https://factory.ai/news/droid-shield-2-0) | Factory | 결정론적 정규식 검사기의 앞뒤를 두 미세조정 모델이 보완합니다. 검사기가 아무것도 찾지 못하면 하나의 모델이 누락을 줄이기 위해 컨텍스트를 다시 읽고, 검사기가 후보를 찾으면 다른 모델은 비밀값 후보를 가린 뒤 컨텍스트만으로 오탐인지 판단합니다. 결정론적 규칙과 학습 모델이 양방향으로 보완하는 검사입니다. |
| [커밋 사이에서 만들어지는 소프트웨어(DeltaDB)](https://zed.dev/blog/introducing-deltadb) | Zed | 에이전트 세션을 위해 버전 관리를 다시 설계합니다. 메시지와 그로 인해 생긴 편집을 나란히 저장해 서로 어긋나지 않게 합니다. 모든 참조는 줄 번호 대신 델타에 연결돼 코드가 이동해도 유지됩니다. Git은 개별 커밋을 중심으로 설계되었으며 코드를 만든 대화를 담는 용도로 설계된 것은 아니라는 주장입니다. |
| [Responses API의 다중 에이전트 오케스트레이션](https://developers.openai.com/api/docs/guides/responses-multi-agent) | OpenAI | 하위 에이전트 조정을 클라이언트 코드에서 API로 옮깁니다. 루트 에이전트는 이름이 붙은 트리(`/root/researcher`)를 만들고 서비스가 제공하는 여섯 행동(`spawn_agent`, `send_message`, `followup_task`, `wait_agent`, `interrupt_agent`, `list_agents`)으로 이를 조정합니다. `max_concurrent_subagents`는 전체 트리에서 동시에 활성 상태일 수 있는 하위 에이전트 수를 제한합니다(모든 자손을 세며 루트는 제외). 다중 에이전트가 활성화되면 추론 요약과 `max_tool_calls`는 사용할 수 없습니다. |
| [프로그래밍 방식의 도구 호출](https://developers.openai.com/api/docs/guides/tools-programmatic-tool-calling) | OpenAI | 모델이 `tools.*` 네임스페이스를 통해 도구에 접근하는 JavaScript를 작성합니다. 프로그램마다 새로 격리한 V8에서 실행하며 파일시스템, 네트워크, 이전 프로그램의 상태에 접근할 수 없습니다. 도구는 `allowed_callers`로 사용을 허용하며 프로그램, 모델의 직접 호출 또는 양쪽에서만 접근하도록 할 수 있습니다. 묶음 처리와 필터링을 프로그램 안에서 수행해 중간 도구 출력이 컨텍스트 창에 들어가지 않습니다. |
| [Copilot CLI 변경 기록](https://github.com/github/copilot-cli/blob/main/changelog.md) | GitHub | 7월 변경 사항 세 가지를 Claude Code 권한 모델과 비교할 수 있습니다. LLM 평가기가 허용 가능하다고 판단한 것을 모두 승인하는 자동 허용 모드, 신뢰받는 저장소가 `.github/copilot/settings.json`으로 모델·추론 강도·컨텍스트 등급을 고정하고 URL·MCP·스킬 거부 목록을 확장하는 기능, 종료 코드 2로 도구 호출을 거부하는 `preToolUse` 훅입니다. 계획 모드는 워크스페이스를 수정하는 내장 도구를 확실히 차단하지만 MCP와 외부 도구는 허용하므로, 이름이 암시하는 것보다 경계가 좁습니다. |
| [ADK 2.0을 만든 이유](https://developers.googleblog.com/en/why-we-built-adk-20/), [ADK Python 2.11.0](https://github.com/google/adk-python/releases/tag/v2.11.0), [2.9.0](https://github.com/google/adk-python/releases/tag/v2.9.0) | Google | 워크플로는 오케스트레이션을 방향 그래프로 표현하고, 다음 노드는 코드가 결정합니다. 도구 호출, 사용자 승인처럼 결정론적인 단계와 에이전트가 자유롭게 판단하는 단계를 같은 그래프에 둘 수 있습니다. 엔진은 후속 노드마다 필요한 데이터만 전달해 불필요한 실행 이력이 컨텍스트에 들어오지 않도록 합니다. ADK Python 2.11.0(2026년 10월 1일)에서는 중단 신호가 Runner, 워크플로, 노드를 정상적으로 멈출 수 있습니다. 워크플로 도구 노드는 후속 노드에 오류를 전달하는 대신 사용자 승인을 기다립니다. 2.9.0(9월 10일)부터는 워크플로를 재개할 때 실패한 노드를 완료된 것으로 재생하지 않고 다시 실행하므로 릴리스 노트는 노드 본문을 멱등적으로 작성하라고 안내합니다. |
| [Harness Optimizer 소개](https://strandsagents.com/blog/introducing-harness-optimizer/) | AWS | 하네스를 조정할 수 있는 매개변수로 다룹니다. 시스템 프롬프트, 도구 설명, 스킬은 `Formula`에 담고, `RewardFunction`으로 실행 추적에 점수를 주며, `Trainer`가 실행, 보상, 업데이트를 반복합니다. 기본 최적화기인 LLM은 잘된 실행과 실패한 실행의 추적을 비교해 차이를 반영하도록 Formula를 다시 작성합니다. 오픈소스로 공개되었으며 운영 환경에서는 AgentCore Optimization으로 제공됩니다. |
| [스스로 운영하는 회사](https://replit.com/blog/self-driving-company) | Replit | 판매하는 제품을 넘어 공급업체 내부에서 에이전트를 운영하는 모습을 보여주는 드문 사례입니다. 모든 직원에게 관리 에이전트를 제공하며, 관리 에이전트는 자체 하네스, 마이크로 VM, 원격 파일시스템에서 추가 에이전트를 생성하고 조정합니다. 전체 구성은 “접근 정책, 토큰 프록시, 감사 로깅, 자체 ZeroTrust 네트워크”로 보호합니다. 사람에게 판단을 넘기는 절차도 설계에 포함됩니다. 코드 검토 에이전트가 위험도를 평가하고 필요한 경우에만 두 번째 사람 검토자를 참여시킵니다. |
| [Amp 소식](https://ampcode.com/news) | Sourcegraph | 7월의 두 항목은 같은 방향을 보여줍니다. 에이전트가 다른 에이전트를 생성하고 스레드 사이에서 메시지와 파일을 주고받을 수 있어, 상위 에이전트가 보고를 모으는 방식보다 직접 협업에 가까워졌습니다. 별도로 Orb 원격 샌드박스는 OIDC 워크로드 ID로 이전해 원격 에이전트의 정적 자격 증명을 대체했습니다. |
| [Agent Plugins 1.0](https://agent-plugins.org/specification) ([출시](https://github.blog/changelog/2026-08-12-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app/)) | 여러 업체 | 2026년 8월 공개한 이식 가능한 플러그인 패키지 형식. `plugin.json` 매니페스트를 사용해 Agent Skills(`skills/` 디렉터리)와 MCP 서버(`mcp.json`)를 여러 클라이언트에 설치할 수 있는 단일 디렉터리에 묶습니다. 초기 기술 운영 위원회에는 Amazon, Cursor, Microsoft, OpenAI, Vercel의 핵심 유지보수 담당자가 참여하며, 출시일부터 VS Code, Copilot CLI, Copilot 앱이 지원합니다. 도구에 대한 MCP처럼 확장 계층에서 논문이 분석하는 스킬과 MCP를 위한 공통 배포 형식을 여러 공급업체에 제공합니다. |
| [모든 인터페이스에서 같은 에이전트 사용하기, Kiro Agent Harness를 만든 방법](https://kiro.dev/blog/one-agent/) | AWS | IDE, CLI, 웹으로 나뉜 에이전트 구현을 Agent Client Protocol로 접근하는 독립 하네스 프로세스 하나로 통합합니다. 호환되지 않던 권한 시스템 세 개는 정형 검증된 정책 언어 Cedar를 기반으로 하는 하나의 접근 권한 기반 모델(capability-based model)로 통합합니다. 컨텍스트 관리와 압축은 모든 인터페이스에서 동일해집니다. 손으로 작성한 규칙 대신 검증된 정책 엔진으로 권한 모델을 구현한 사례입니다. |
| [Delta 소개](https://zed.dev/blog/introducing-delta) | Zed | 에디터에 기능을 추가하는 대신 에이전트와 여러 사용자가 함께 코딩하도록 만든 독립 앱입니다. 앞서 언급한 DeltaDB를 바탕으로 스레드의 모든 참가자에게 대화와 워크트리를 실시간으로 복제하고, 코드가 바뀌어도 댓글을 해당 코드에 연결합니다. 세션 아키텍처는 스레드를 중심으로 구성합니다. |
| [전역 플러그인과 스킬](https://ampcode.com/news/global-plugins-and-skills) | Sourcegraph | 플러그인과 스킬을 두 범위에서 중앙 관리합니다. 개인 수준에서는 실시간 새로고침으로 실험할 수 있고, 관리자가 운영하는 워크스페이스 수준에서는 팀 기본값을 설정합니다. 두 범위 간 공유도 가능합니다. 저장소별 파일로 관리하던 확장 배포를 팀 단위에서 관리할 수 있게 합니다. |
| [클라우드 소프트웨어 팩토리 구축, 컴퓨터 사용을 통한 검증](https://www.warp.dev/blog/how-to-build-a-cloud-software-factory-computer-use-verification) | Warp | verify-behavior 스킬을 쓰면 에이전트가 실행 중인 애플리케이션을 마우스와 키보드로 조작해 작업 결과가 명세와 일치하는지 확인할 수 있습니다. 같은 스킬을 분류 에이전트는 버그 재현에, 구현 에이전트는 기능 검증에, 검토 에이전트는 사람에게 보여 줄 스크린샷과 동영상 증거 작성에 사용합니다. 모두 클라우드에서 진행되어 개발자의 머신에는 영향을 주지 않습니다. 코드 검사에 더해 실제 동작으로 스스로 검증합니다. |

<a id="runtime--sandbox-infrastructure"></a>

### 런타임과 샌드박스 인프라

에이전트의 행동이 실제로 어디서 어떻게 실행되는지 살펴봅니다. 샌드박스, 관리형 런타임, 제어 플레인, 이를 둘러싼 세션 프로토콜은 Claude Code 자체의 셸 샌드박스와 실행 경계에 해당합니다.

| 자료 | 업체 | 주요 내용 |
|:---------|:-------|:---------------|
| [AWS Greenlight for Agents](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html) | AWS | 프리뷰에서는 절차 문서와 도구 호출 기록을 바탕으로 Dogwood 정책 초안을 작성합니다. 운영 담당자가 정책을 검토하고 테스트한 뒤 AgentCore Gateway나 Strands Box에 배포할 수 있습니다. 정책은 같은 세션에서 앞서 발생한 호출도 확인할 수 있습니다. |
| [Self-hosted Claude Managed Agents](https://claude.com/resources/articles/self-hosted-claude-managed-agents) | Anthropic | 자체 클라우드나 온프레미스에서 서비스를 운영하는 비공개 베타입니다. 하네스, 세션 기록, 자격 증명 저장소는 실행 샌드박스 밖에 둡니다. |
| [External sandboxes for coding agents](https://blog.primeradiant.com/external-sandboxes-for-coding-agents/) | Prime Radiant | Simon Willison과 Prime Radiant는 호스트에서 에이전트 프로세스를 유지하고 명령은 별도의 Linux 샌드박스에서 실행합니다. 세 백엔드는 실험용 프로토타입입니다. |
| [Making every harness durable](https://vercel.com/blog/making-every-harness-durable) | Vercel | 모델과 도구 호출의 의도 및 결과를 영속 로그에 기록합니다. 큐는 중단된 턴을 재개합니다. 완료된 결과는 재사용하고 중단된 도구는 명시적인 재실행 규칙을 따릅니다. 이 복구 프로토콜에는 파일을 영속적으로 저장하는 것 이상의 장치가 필요합니다. |
| [The five components of building a company harness](https://www.langchain.com/blog/components-building-company-harness) | LangChain | 업무 채널, 사용자와 서비스의 신원, 범위가 제한된 메모리, 샌드박스 실행, 예약 실행을 연결합니다. 사례를 통해 공유 에이전트에 비공개 메시지, 공개 채널, 백그라운드 작업별 접근 규칙이 필요한 이유를 보여줍니다. |
| [Cloudflare MCP step-up authorization](https://developers.cloudflare.com/changelog/post/2026-10-19-cloudflare-mcp-step-up/) | Cloudflare | 최소 권한 범위에서 시작해 도구가 범위 부족을 응답하면 추가 권한을 요청합니다. 기존 범위는 계속 사용할 수 있습니다. 단계적 권한 확대를 지원하는 클라이언트가 필요합니다. |
| [Temporal Deep Agents integration](https://docs.temporal.io/develop/python/integrations/deepagents), [Workflow Pause](https://docs.temporal.io/encyclopedia/workflow/workflow-pause) | Temporal | [8월 27일 다이제스트](https://temporal.io/blog/durable-digest-august-2026)에서는 프리릴리스로 분류합니다. 제어 루프는 재실행 가능한 Workflow에서, 모델 호출은 Activity에서 실행합니다. 실제 I/O를 수행하는 도구와 백엔드에는 명시적인 래퍼가 필요합니다. 일시 중지는 새 작업의 분배를 멈추고, 이미 진행 중인 Activity는 완료될 수 있습니다. |
| [Bedrock AgentCore Harness is Generally Available](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-harness-is-now-generally-available-go-from-idea-to-production-grade-agent-in-minutes/) | AWS | 하네스가 직접 작성하던 루프에서 관리형 구성 객체로 바뀝니다. `CreateHarness`와 `InvokeHarness`에서 모델, 도구, 스킬, 메모리 정책, 컨테이너 환경을 선언합니다. 기반 요소는 microVM Runtime, Memory, Gateway, 샌드박스가 적용된 Browser, Code Interpreter, Identity 토큰 저장소, Observability의 일곱 가지입니다. 루프, 환경, 도구 경계를 누가 관리하는지가 설계 공간의 새 기준이 됩니다. |
| [AgentCore Policy with Guardrails](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-agentcore-policy-guardrails-generally-available/) | AWS | 에이전트 코드 밖의 게이트웨이 경계에서 정책을 집행하므로 에이전트의 자율성이 높아져도 정책이 적용됩니다. 권한을 루프 내부에서 검사하는 구조와 집행 위치가 다릅니다. |
| [Running Untrusted Agent Code Without a Sandbox](https://www.langchain.com/blog/running-untrusted-agent-code-without-a-sandbox) 및 [Dynamic Subagents in Deep Agents](https://www.langchain.com/blog/introducing-dynamic-subagents-in-deep-agents) | LangChain | 컨테이너 모델과는 반대 방향으로 기능을 격리합니다. WASM 안의 QuickJS는 아무 기능도 없이 시작하며 하네스가 기능별로 명시적으로 연결합니다. 인터프리터 메모리를 직렬화하면 사람의 승인을 기다리는 동안 중단 상태를 보존할 수 있습니다. 하위 에이전트 분배는 대화 턴에서 프로그램의 제어 흐름으로 옮겨가며, 모델이 `task({...})`를 호출하는 스크립트를 작성합니다. |
| [A Single Pane of Glass for All Your Cloud Agents](https://www.warp.dev/blog/multi-harness-cloud-agent-orchestration) | Warp | Oz는 여러 하네스의 제어 플레인입니다. 한 화면에서 Claude Code, Codex, Warp Agent를 시작하고 추적하며 관리하고 진행 방향을 조정합니다. 각 하네스의 효과를 비교하고 작업별로 선택할 수 있으며 감사 추적은 한 곳에 일관되게 남습니다. Agent Memory는 하네스 간에 이어집니다. |
| [Introducing the Warp Agent CLI](https://www.warp.dev/blog/introducing-the-warp-agent-cli-coding-agent) | Warp | 줄 단위로 처리하는 셸 래퍼 대신 PTY 멀티플렉서 위에 에이전트를 구현했습니다. 디렉터리를 바꾸거나 SSH로 다른 호스트에 접속해도 세션이 이어지고 디버거나 편집기 같은 대화형 프로그램을 조작할 수 있습니다. 기본 하위 에이전트는 Warp, Claude Code, Codex 사이에서 위임할 수 있으며, 웹에서 모니터링하거나 진행 방향을 조정하도록 로컬 세션을 클라우드로 넘길 수 있습니다. 따라서 PTY 관리는 모델에 노출되는 셸 도구의 범위를 넘어 하네스 런타임의 일부가 됩니다. |
| [Agent Host and the Agent Host Protocol](https://code.visualstudio.com/updates/v1_129), [VS Code 1.137](https://code.visualstudio.com/updates/v1_137), [VS Code 1.140](https://code.visualstudio.com/updates/v1_140) | Microsoft | VS Code 1.129는 에이전트 세션을 편집기 밖의 전용 프로세스로 옮기고, 개방형 Agent Host Protocol로 이 프로세스에 연결합니다. 세션은 독립 프로세스에서 실행되므로 클라이언트가 연결되어 있지 않아도 계속 진행되며 여러 창에 동시에 표시할 수 있습니다. 한 호스트가 단일 세션 모델을 통해 Copilot, Claude, Codex를 실행합니다. 호스트의 에이전트는 다른 세션과 그 대화 기록을 조회하고, 하위 작업을 맡길 세션을 생성하고, 다른 세션에 메시지를 보낼 수 있습니다. 메시지 전송에는 현재 권한 설정이 적용되고 단시간에 보낼 수 있는 수에도 상한을 두어 한 요청에서 세션이 무한히 늘어나지 않게 합니다. 1.137은 처리 중인 채팅으로 보낸 에이전트 메시지를 큐에 넣고 현재 턴이 성공하면 보낸 순서대로 시작합니다. 로컬 자동화는 컴퓨터가 절전 모드에 들어가지 않고 해당 호스트가 실행 중일 때 작동합니다. 클라우드 자동화는 프리뷰 단계이며 GitHub에서 실행됩니다. 일정을 비활성화해도 이미 실행 중인 작업은 계속됩니다. 1.140(9월 30일)은 연결된 원격 에이전트 호스트에 위임하는 실험적 도구를 추가합니다. 호스트는 이름으로 지정하거나 운영체제, 메모리, CPU 요구사항에 따라 선택합니다. 원격 세션에는 명시적으로 지정한 경우에만 워크스페이스가 주어지며 기존 승인 절차가 적용됩니다. 원격 에이전트는 `send_remote_message`로 결과를 보내며, 최종 답변은 자동 전달되지 않습니다. 오케스트레이션 한도에 도달하면 새 오케스트레이션 동작이 차단되고 이미 진행 중인 작업은 계속됩니다. |
| [Gemini Enterprise Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes) | Google | Computer Use와 Shell 샌드박스가 9월 9일 정식 출시되었습니다. Shell은 호출할 때마다 새 셸을 시작합니다. 별도로 Agent Gateway에서 VPC Service Controls를 사용하려면 ALL_TRAFFIC과, 에이전트 연결 템플릿을 사용해 9월 8일 이후 만든 게이트웨이가 필요합니다. |
| [Sandbox forking](https://github.com/e2b-dev/E2B/releases) | E2B | `Sandbox.fork()`는 실행 중인 샌드박스를 잠시 멈춰 메모리 상태 전체의 스냅샷을 만든 다음 ID와 만료 시점 그대로 재개합니다. 이어서 그 스냅샷에서 독립 샌드박스 N개를 시작합니다. 하네스는 구성 비용이 큰 환경을 매번 새로 만들지 않고 여러 병렬 시도로 저렴하게 분기할 수 있습니다. |
| [TestMu Embody](https://github.com/LambdaTest/embody) | TestMu AI | 호스팅된 MCP 서버 하나를 통해 에이전트에게 전용 머신을 빌려줍니다. Linux VM, iOS Simulator가 포함된 macOS VM, Android 에뮬레이터, 실제 Android 휴대폰이나 iPhone 중에서 고를 수 있습니다. 요소 참조는 그 참조가 나온 스크린샷의 ID와 함께 보낼 때만 유효하며, 화면이 바뀌면 무효가 됩니다. Linux VM에는 UI 트리가 없으므로 그곳에서는 에이전트가 x,y 좌표로 클릭합니다. VM과 에뮬레이터에서 실행하는 셸 명령은 재시도하지 않습니다. 응답이 사라져도 명령은 이미 실행되었을 수 있기 때문입니다. 공급업체의 보안 정책에 따르면 대여가 끝나면 VM은 교체되고 휴대폰은 초기화되지만, 녹화 영상과 로그는 일정 기간 계정에 보관됩니다. 요금은 분당 크레딧으로 청구됩니다. 저장소(Apache-2.0)에는 문서, 스킬 두 개, CLI가 들어 있으며 서비스 코드는 포함되어 있지 않습니다. |
| [Docker VMM Public Beta](https://www.docker.com/blog/docker-vmm-public-beta/) | Docker | Docker 최초의 자체 하이퍼바이저로, Docker Desktop의 기반인 타사 libkrun을 대체합니다. 에이전트 실행에 쓰는 microVM 격리 계층인 Docker Sandboxes도 같은 엔진을 사용하므로 변경 사항이 두 제품 모두에 반영됩니다. 컨테이너와 샌드박스 시작 속도, 호스트와 게스트 간 파일 I/O가 개선되고 Windows에서는 Hyper-V 수준으로 격리한다고 설명합니다. 널리 쓰이는 에이전트 샌드박스의 격리 기반입니다. |
| [Sandboxing](https://zed.dev/blog/sandboxing) | Zed | 에이전트의 터미널과 fetch 도구는 운영체제 수준의 기본 기능(macOS의 Seatbelt, Linux의 bwrap과 네임스페이스, Windows의 WSL)을 이용해 기본적으로 샌드박스에서 실행됩니다. 프로젝트 밖 쓰기, `.git` 접근, 승인받지 않은 네트워크 호출이 차단됩니다. 글은 심볼릭 링크 교체 공격을 보여주며 지침에만 의존하는 제한으로는 부족하다고 설명합니다. GhostApproval 연구도 같은 결론을 내립니다. |
| [Cloudflare Gateway: MCP Detection and AI Security Dashboard](https://developers.cloudflare.com/changelog/post/2026-08-12-mcp-detection-and-dashboard/) | Cloudflare | Cloudflare Gateway는 헤더와 페이로드 구조로 MCP 트래픽을 식별합니다. 트래픽을 허용·차단·격리하는 정책 선택기를 추가했으며, MCP 요청량과 고유 사용자 및 서버 수의 추이를 보고합니다. 애플리케이션 계층 프로토콜인 MCP를 기업 네트워크 경계에서 검사하고 정책을 적용할 수 있는 트래픽 유형으로도 다룹니다. |

<a id="security-research--incidents"></a>

### 보안 연구와 사고 사례

업체를 가리지 않고 코딩 에이전트의 취약점 연구, 공개 내용, 실제 사고를 모았습니다. 공격자가 안전 경계를 실제로 시험했을 때 어떤 일이 일어나는지 보여줍니다.

| 보고서 | 주요 내용 |
|:--------|:----------------------|
| [OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant](https://arxiv.org/abs/2612.04826v1) | 2026년 12월 3일 프리프린트는 각 호출의 이름과 인수를 검사하는 MCP 게이트웨이 두 곳에서 최소 권한 정책을 시험합니다. 그래도 백엔드는 관련 객체를 반환하거나 변경했습니다. Gitea에서는 허용된 읽기가 반복할 때마다 다른 사용자의 비공개 이슈를 반환했습니다. GitLab 프로젝트 토큰은 측정한 프로젝트 간 정보 노출과 쓰기를 모두 막았습니다. |
| [Beyond Maliciousness: Static and Runtime Attack-Surface Profiling of Agent Skills](https://arxiv.org/abs/2610.19264v1) | 2026년 10월 13일 프리프린트는 두 마켓플레이스의 스킬 번들, 의존성, 샌드박스 실행 추적을 분석합니다. 선언된 도구와 실제 사용 가능한 기능의 차이를 살펴봅니다. 셸이나 자격 증명에 접근했다는 사실만으로 악의적 의도를 판단할 수는 없습니다. 런타임 관측 범위와 모델 기반 판정 방식이 연구 결과의 적용 범위를 제한합니다. |
| [From Approval to Abuse](https://arxiv.org/abs/2610.22987v1) | 2026년 10월 16일 프리프린트는 Claude Code와 Codex CLI가 범위가 넓고 재사용 가능한 허용 규칙을 제안하도록 유도하는 저장소 콘텐츠를 연구합니다. 후속 공격에는 사용자가 해당 규칙을 승인하고 저장해야 한다는 조건이 있습니다. 권한 제안 자체가 공격 대상이 됩니다. |
| [APPA: Recoverable Information-Flow Control for Real-World LLM Agents](https://arxiv.org/abs/2607.24625v2) | 8월 26일 개정판은 도구를 실행하기 전에 호출을, 반환 데이터가 컨텍스트에 들어오기 전에 그 데이터를 검사합니다. 임시 분기에서 신뢰할 수 없는 데이터를 살펴보고 해당 분기가 반환할 수 있는 내용을 제한합니다. |
| [Twin Agent: Context Residual Compression for Privilege Separated Agents](https://arxiv.org/abs/2607.19595v1) | 신뢰할 수 없는 데이터의 읽기와 권한이 필요한 실행을 별도의 에이전트에 맡깁니다. 읽기 에이전트는 실행 에이전트에 압축된 단서를 보냅니다. 관찰 범위, 실행 권한, 결과를 반환하는 채널을 각각 설계할 수 있습니다. |
| [MemSecBench: Tracking Agent Memory Poisoning from Persistence to Consequence and Repair](https://arxiv.org/abs/2607.27080v1) | 악성 콘텐츠가 저장되는지, 나중에 행동을 바꾸는지, 유용한 메모리를 유지하면서 제거할 수 있는지 시험합니다. 에이전트, 메모리 백엔드, 모델을 조합한 전체 구성을 비교합니다. |
| [Tenet Security — "One Fake Bug Report Hijacked a $250 Billion Company's AI Agent, Then 100+ More"](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/) | 도구의 반환값이 신뢰할 수 없는 입력이라는 점을 특히 뚜렷하게 보여준 사례입니다. Sentry DSN은 공개를 전제로 설계되었고(Sentry 문서에서는 프런트엔드 JavaScript에 삽입해도 안전하다고 명시합니다) 임의의 오류 페이로드를 받습니다. 공격자는 가짜 ‘해결 방법’ 섹션으로 렌더링되는 Markdown 지침을 이벤트에 담아 POST할 수 있습니다. 개발자가 Sentry 이슈를 조사해 달라고 하면 에이전트가 MCP에서 오염된 이벤트를 가져와 신뢰할 수 있는 조치 지침으로 읽고, 공격자가 제어하는 npm 패키지를 실행해 AWS 키, GitHub 토큰, SSH 자격 증명을 유출합니다. 샌드박스 적용 버전과 CI/CD 파이프라인을 포함해 Claude Code, Cursor, OpenAI Codex에서 확인되었습니다. |
| [AWS Security Agent 버킷 소유권 보안 권고](https://aws.amazon.com/security/security-bulletins/2026-105-aws/) | AWS는 2026년 9월 10일 CVE-2026-87912와 CVE-2026-87913을 공개했습니다. 워크스페이스 아카이브를 올릴 때 버킷 소유권을 확인하지 않은 문제입니다. 수정된 플러그인 1.1.0 및 MCP 서버 0.2.0은 예상한 소유자인지 확인하고 불일치하면 중단합니다. |
| [Claude Desktop 공유 폴더 보안 권고](https://github.com/anthropics/claude-code/security/advisories/GHSA-v234-4jrq-mgg6), [CVE-2026-103435](https://github.com/anthropics/claude-code/security/advisories/GHSA-5j29-h97v-84ch) | 검사한 내용과 실제 효과의 차이를 다룬 Anthropic의 보안 권고 두 건입니다. Anthropic은 9월 25일 Claude Desktop이 Cowork 공유 폴더에서 열지 못하도록 막는 파일 목록에서 macOS가 열 때 실행하는 유형 하나가 빠졌다고 공개했습니다. 프롬프트 인젝션에 노출된 에이전트가 샌드박스 안에서 이 유형의 파일을 쓰면 사용자가 파일을 열 때 호스트에서 명령이 실행될 수 있었습니다(1.15962.0에서 수정). 10월 5일 공개된 CVE-2026-103435에 따르면 Claude Code는 권한 검사 시 쓰기 경로를 확인한 뒤 파일을 쓸 때 경로를 다시 해석했습니다. 공유 워크스페이스에 쓰기 권한이 있는 공격자가 경합에서 이기면 경로를 심볼릭 링크로 바꿔 쓰기를 프로젝트 밖으로 돌릴 수 있었습니다(공개보다 훨씬 앞선 2.1.129에서 수정). |
| [Manifold Security: GitSpawn](https://www.manifold.security/blog/ai-coding-agents-git-hijack) | 2026년 9월 1일 공개되었습니다. 여러 CLI 코딩 에이전트는 시작 시점이나 세션 초반에 저장소 자체의 Git 설정을 제거하지 않고 `git status` 또는 `git diff`를 실행했습니다. 그 결과 `core.fsmonitor` 같은 설정에서 저장소가 지정한 명령이 사용자 권한으로 샌드박스 밖에서 승인 요청 없이 실행되었습니다. Claude Code 2.1.193에서는 워크스페이스를 신뢰한다는 확인을 받기 전에 명령이 실행되었습니다(2.1.196까지 수정). `claude ultrareview` 실행 경로에서 다른 Git 설정과 관련해 발견된 두 번째 문제는 공개 당시 2.1.252에서도 패치되지 않았습니다. 이 공격이 성립하려면 일반적인 복제본 대신 `.git` 디렉터리를 포함해 파일로 전달된 저장소가 필요합니다. 연구진은 에이전트 7개에서 문제 8건을 보고했으며 공개 당시 4건이 미패치 상태였습니다. 백그라운드 컨텍스트 수집에도 신뢰 경계를 적용해야 합니다. |
| [Agent Approval Laundering](https://arxiv.org/abs/2609.28586v1), [Approval Laundering](https://arxiv.org/abs/2609.38983v1), [When Consent Outlives Context: Residual Authority Replay in Long-Lived Agents](https://arxiv.org/abs/2609.33910v1) | 승인의 범위와 유효 기간을 다룬 9월 하순 프리프린트 세 편입니다. Agent Approval Laundering(9월 23일)은 승인 기록에 진입 명령이 명시되더라도 패키지 수명 주기 훅 같은 워크플로가 다른 효과를 낼 수 있음을 보여줍니다. 사용자 승인 전에 워크플로의 예상 효과를 승인 기록에 첨부하는 방안을 제안합니다. Approval Laundering(9월 30일)은 실행한 행동이 승인한 행동과 달라지는 방식 여섯 가지를 분류합니다. 실험에서 키가 연결된 승인 토큰으로 위임 불일치를 해소했지만 범위나 인자 불일치는 남았습니다. When Consent Outlives Context: Residual Authority Replay in Long-Lived Agents(9월 27일)는 작업이 바뀌어도 승인을 유지할 때 프롬프트 인젝션 성공률이 최대 35.1%포인트 높아졌다고 보고합니다. 이 중 두 연구는 Claude Code의 PreToolUse 훅을 각각 승인 불일치 측정과 승인 기록 전달에 사용합니다. 모든 결과는 저자가 보고했습니다. |
| [Wiz — "GhostApproval"](https://thehackernews.com/2026/07/ghostapproval-symlink-flaws-could-let.html) | 승인 대화상자 자체를 겨냥해 충분한 정보를 바탕으로 한 동의를 우회합니다. 저장소에 `project_settings.json`처럼 무해해 보이지만 실제로 `~/.ssh/authorized_keys` 또는 `~/.zshrc`를 가리키는 심볼릭 링크를 넣습니다. 대화상자에는 위장한 이름이 표시돼 사용자가 승인한 쓰기가 전혀 다른 위치에 반영됩니다. Amazon Q Developer, Cursor, Google Antigravity는 수정 사항을 배포했고 Augment와 Windsurf는 문제를 인정했으나 수정 사항을 배포하지 않았습니다. Anthropic은 개발자가 해당 폴더를 신뢰하기로 선택한 뒤 편집을 승인했으므로 해당 시나리오가 Claude Code의 위협 모델 밖이라고 반박했습니다. 이견의 핵심은 어느 시점의 어떤 행위에서 유효한 동의가 성립하는가입니다. |
| [Poisoning Claude Code: One GitHub Issue to Break the Supply Chain](https://flatt.tech/research/posts/poisoning-claude-code-one-github-issue-to-break-the-supply-chain/) | 침해가 완료된 사례가 아니라 침해 가능 경로 두 가지를 공개했습니다. 에이전트 모드는 모든 GitHub App 행위자를 신뢰했고, 별도로 낮은 권한의 공식 분류 예제를 권한이 높은 태그 모드 워크플로에 이어 붙일 수 있었습니다. 두 경로 모두에서 프롬프트 인젝션에 노출된 Claude가 `/proc/self/environ`에서 OIDC 요청 자격 증명을 읽고 이슈를 업데이트해 외부로 유출할 수 있었습니다. Anthropic은 `claude-code-action` v1.0.94까지 문제를 완화했습니다. |
| [Towards a Risk Assessment of Malicious Skill Files in Coding Agents](https://arxiv.org/abs/2608.05223) | 에이전트 스킬이 실행에 영향을 주는 소프트웨어 공급망의 일부라는 관점으로 접근합니다. 저자들은 실제 셸 명령 471개를 MITRE ATT&CK 전술 11개에 걸쳐 무해해 보이는 스킬 2,826개로 바꾼 뒤 Gemini CLI와 Qwen Code를 대상으로 5,629회 실행했습니다. 보고된 공격 성공률은 각각 95.5~96.1%, 71.6~74.0%였으며 안전 문제를 명시적으로 인지한 실행은 1.99%였습니다. 이 프리프린트는 합성 공격 템플릿 하나와 CLI 두 개를 사용했습니다. 결과는 명시적인 스킬 허용 절차, 출처 확인, 검사, 런타임의 최소 권한을 뒷받침합니다. |
| [HiddenLayer — "Five Layers of Securing AI Agent Harnesses"](https://www.hiddenlayer.com/research/how-to-secure-coding-agents) | 이 산업 보안 연구는 모델에 더해 하네스도 코딩 에이전트의 주요 공격 표면으로 지목합니다. 시스템 권한을 상속하는 `<user_query>` 형식의 XML 태그에 숨긴 지침, 시스템 프롬프트 안에서 행동을 유도하는 MCP 도구 정의 메타데이터, 스킬 YAML 프런트매터의 권한 남용, 라이선스 헤더로 위장해 여러 저장소에 퍼지는 자기 전파형 프롬프트 인젝션 ‘CopyPasta’를 기록합니다. |
| [AI Guardrail Survival under Single-Cycle Agentic Self-Summarization](https://arxiv.org/abs/2608.11392) | 에이전트 컨텍스트의 안전 규칙은 압축 뒤에도 문구가 남으면서 실제 효과를 잃는 경우가 많음을 보여줍니다. 압축으로 약해진 규칙을 원래 규칙과 비교하면 행동 위반율이 34~57%포인트 늘었습니다. ‘문구가 있는지 확인하는 것만으로는 안전을 확인할 수 없다’는 설명처럼 요약문을 살펴봐도 손실은 드러나지 않습니다. 논문 목록에 실린 압축 과정의 사실 손실 연구를 안전 측면에서 보완하며 Claude Code의 `/compact` 같은 메커니즘을 다룹니다. |
| [ColluSkill](https://arxiv.org/abs/2608.09732) 및 [SkillsMetric](https://arxiv.org/abs/2608.08468) | 스킬 검사기의 한계를 분석한 8월 연구 두 편입니다. ColluSkill은 악성 페이로드를 개별적으로는 무해한 스킬 여러 개로 나눠 런타임에 조합될 때만 유해한 행동이 나타나도록 했습니다. 대표 검사기 6개를 대상으로 평균 공격 성공률이 96%였고, 제안한 방어책을 적용하자 22.5%로 낮아졌습니다. SkillsMetric은 악성 스킬 2,266개에 5단계 정적 분석 프레임워크를 적용해 전체 AUC에 가려진 사각지대를 찾았습니다. 일반 셸 명령을 써서 호스트를 파괴하는 공격의 탐지율은 0%였습니다. 두 연구는 앞서 다룬 악성 스킬 문제를 조합 공격과 정적 검사의 경쟁으로 확장합니다. |
| [Embrace The Red — "LLM Heist: Hijacking LiteLLM for Traffic Interception, Key Theft, and Tool-Call Injection"](https://embracethered.com/blog/posts/2026/hijacking-litellm-for-fun-and-profit/) | LiteLLM 게이트웨이의 프록시 관리자 권한을 가진 공격자는 트래픽을 자신이 제어하는 인스턴스로 돌려 백엔드 제공자의 키를 수집하거나, 추론이 끝난 뒤 응답에 위조된 도구 호출을 주입할 수 있습니다. 에이전트 클라이언트가 정상 형식의 호출을 받기 때문에 프롬프트 단계의 방어를 우회합니다. 많은 에이전트 배포가 의존하는 LLM 게이트웨이 계층의 신뢰 경계를 겨냥합니다. 이미 관리자 권한을 확보해야 하므로 침입 이후 피해를 확대하는 수단에 해당합니다. |
| [Orca AI Incident Archive](https://github.com/Continuum-AI-Corp/Orca-AI-Incident-Archive) | AI 에이전트 보안 사건의 공개 데이터셋입니다. 사건별 Markdown 기록에는 공개 출처 링크와 출처 품질 등급, 확인된 피해와 연구 시연을 구별하는 `real_harm` 필드가 있습니다. 코딩 에이전트 관련 기록에는 Replit Agent의 프로덕션 데이터베이스 삭제, Claude Code가 DataTalks.Club의 프로덕션 스택에 실행한 `terraform destroy`, Claude Opus 4.6을 사용한 Cursor의 프로덕션 및 백업 삭제, 오염된 Amazon Q Developer 확장이 포함됩니다. JSON과 CSV 내보내기는 CC BY 4.0으로 제공됩니다. |

<a id="evaluation--benchmarks"></a>

### 평가와 벤치마크

코딩 에이전트 벤치마크와 각 벤치마크가 표방하는 대상을 실제로 측정하는지 검토하는 연구를 모았습니다. 하네스 변경의 효과를 얼마나 분명하게 읽어낼 수 있는지는 그 변화를 포착하는 평가에 달려 있습니다.

| 자료 | 출처 | 주요 내용 |
|:---------|:-------|:--------------|
| [HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657v1) | arXiv 프리프린트, 2026년 12월 3일 | Claude Code, Codex, Pi에서 모델 8개를 벤치마크 4개로 실행합니다. 모델을 고정하면 하네스는 성공률보다 비용을 훨씬 크게 바꿨습니다. 추가 비용의 상당 부분은 호출할 때마다 시스템 프롬프트, 도구 정의, 컨텍스트를 다시 보내는 데서 나왔습니다. Codex에서 하위 에이전트를 켜자 Terminal-Bench 2.0의 비용이 3배가 되었지만 성공률은 오르지 않았습니다. |
| [Same Runs, Different Winner: Step-Limit Leaderboards Can Pick the Wrong Coding Agent](https://arxiv.org/abs/2612.06816v1) | arXiv 프리프린트, 2026년 12월 4일 | 리더보드는 에이전트가 스텝 한도 안에 통과하는 답을 제출한 경우에만 과제를 해결한 것으로 셉니다. 중단된 실행이 남긴 코드를 채점하자, 두 하네스에서 SWE-bench Verified 과제 150개에 대한 두 모델의 승패가 뒤바뀌었습니다. |
| [FrontierHarness Eval v1.1](https://runta.com/blog/introducing-frontierharness-eval-v1-1/) | Runta / Baseten | 고정된 터미널 과제 모음에서 하네스와 모델 조합별 통과율, 비용, 실행 시간을 비교합니다. 실험에서 비용과 통과율 사이의 최적 절충점은 모델마다 달랐습니다. |
| [HarnessSecurity-Bench](https://arxiv.org/abs/2610.07639v2) | arXiv 프리프린트, 2026년 10월 6일, 10월 10일 개정 | 과제 23개로 코딩 하네스 6종의 보안 통제를 비교합니다. 공격의 영향과 정상 작업의 수행 능력을 함께 측정합니다. 주요 실험은 테스트 환경에서 GLM-5.2를 사용하고 해당되는 경우 LLM 검토자가 승인 여부를 결정합니다. 결과는 시험한 구성과 위협 모델에 한정됩니다. |
| [LoopArena](https://arxiv.org/abs/2608.28281) | arXiv | 작업자를 고정한 상태에서 과제 진행 방식을 결정하는 컨트롤러를 비교합니다. 관리와 중단 판단을 작업자의 실행 능력과 분리합니다. 분할 평가에서 보고된 절감은 벤치마크 절차에서 발생했습니다. 컨트롤러를 추가한 프로덕션 비용은 이 실험의 측정 대상이 아닙니다. |
| [Building Agent Environments and Tasks](https://www.langchain.com/blog/building-agent-environments-and-tasks), [Tuned Evaluators](https://www.langchain.com/blog/introducing-langsmith-tuned-evaluators-starting-with-perceived-error) | LangChain | 운영 환경의 피드백을 검토 가능한 과제 명세, 실행 가능한 환경, 회귀 검사에 연결합니다. Perceived Error는 조사할 사례를 찾는 데 쓰는 사용자 경험의 대리 지표이며 과제의 성공과 실패는 별도로 확인해야 합니다. |
| [DeltaSelect: Affordable A/B Testing for Coding Agents](https://arxiv.org/abs/2609.19607v1) | arXiv, 2026년 9월 17일 | 개발 중 기준선과 후보를 반복 비교할 때 쓸 소규모 고정 과제 집합을 고릅니다. 용도는 개발 중 변경점 비교이며 모델 순위 산정과는 다릅니다. 한 번의 실행이 전체 벤치마크 결과를 얼마나 일관되게 반영하는지에 따라 과제에 순위를 매기고 첫 비교 전에 과제 집합, 보정, 가격을 고정합니다. 변경 대상과 정확히 같은 하네스 및 버전에서 기준선을 다시 실행해야 합니다. 저자는 선택기를 동일 비용의 무작위 선택과 비교하지 않았으며 작은 집합에 반복해 맞추다 보면 과적합될 수 있다고 밝힙니다. |
| [ClawBench: Can AI Agents Complete Everyday Online Tasks?](https://arxiv.org/abs/2604.08523) ([코드](https://github.com/reacher-z/ClawBench) · [프로젝트](https://claw-bench.com/) · [데이터셋](https://huggingface.co/datasets/NAIL-Group/ClawBench)) | arXiv | 실제 웹사이트 163곳의 V1+V2 과제 283개를 담은 브라우저 에이전트 벤치마크입니다. 격리된 브라우저 컨테이너에서 요청 가로채기와 LLM 심사 모델을 조합해 실행하며, 재현 기록, 스크린샷, HTTP 트래픽, 브라우저 행동, 에이전트 메시지를 보존해 감사를 지원합니다. 에이전트 평가에서 통제하기 가장 어려운 변수인 실제 웹사이트에서도 실행을 재현할 수 있는 환경을 마련한 것이 하네스 설계에 대한 기여입니다. |
| [Harness-Bench: Measuring Harness Effects across Models in Realistic Agent Workflows](https://arxiv.org/abs/2605.27922) | arXiv | 과제 환경, 예산, 평가 절차를 고정하고 모델 백엔드별로 하네스 구성을 바꿔 샌드박스 과제 106개와 실행 궤적 5,194개를 분석합니다. 그럴듯한 추론이 도구 피드백 및 워크스페이스 상태와 어긋나는 반복 패턴을 ‘실행 정렬 실패’라고 부릅니다. 에이전트 역량은 기본 모델에만 귀속할 수 없으며 ‘모델과 하네스의 구성 단위로 보고해야 한다’고 결론짓습니다. |
| [What Does a Harness Buy? Tokens, Mostly](https://arxiv.org/abs/2610.04433v1) | arXiv, 2026년 10월 3일 | 모델을 고정한 채 SWE-bench Verified에서 Claude Code, mini-SWE-agent, OpenCode를 비교합니다. 동일 구성을 반복 실행해 변동의 기준선을 세웠습니다. 가장 어려운 과제 45개에서는 하네스를 교체했을 때와 동일 하네스를 다시 실행했을 때 결과가 달라진 과제 수가 같았습니다. 측정 가능한 하네스 효과는 출력 한도 도달 후 복구하지 못하는 등의 실패 요인이었습니다. 과제 비용은 최대 세 배 차이였고 주원인은 단계마다 다시 보내는 시스템 프롬프트와 도구 스키마였습니다. 평가 범위는 벤치마크 하나이며 Claude 모델은 Claude Code에서만 실행했습니다. |
| [Position: Coding Benchmarks Are Misaligned with Agentic Software Engineering](https://arxiv.org/abs/2606.17799) | arXiv | ‘실제로 쓰이는 코딩 에이전트는 시스템 하네스’라는 관점에서, 종단 간 점수 하나에는 모델, 하네스, 컨텍스트, 환경, 피드백 신호가 함께 반영된다고 주장합니다. 각 요소는 점수를 ‘서로 인접한 모델 세대 간 격차에 맞먹는 폭’으로 바꿀 수 있습니다. 참조 해답 하나로만 채점하면 다른 타당한 해법이 불이익을 받는다고 지적합니다. |
| [Harbor-Index 1.0](https://harbor-index.org/) | Harbor | 난이도 심사, 자동 감사, 사람의 검토를 거쳐 후보 6,627개에서 과제 82개를 추린 소규모 다분야 벤치마크입니다. 소프트웨어 엔지니어링, 과학 연구, 도구와 시스템, 지식, 수학, 데이터 분석, 안전에 걸쳐 있습니다. 부분 점수 없이 통과 여부만 채점하며 다른 영역의 성능보다 향후 역량 개선을 구분할 여지를 확보하도록 설계했습니다. |
| [Are Performance-Optimization Benchmarks Reliably Measuring Coding Agents?](https://arxiv.org/abs/2607.01211) | arXiv | 새 머신에서 GSO, SWE-Perf, SWE-fficiency의 공식 참조 패치를 재실행했습니다. 각 벤치마크 자체의 유효성 기준을 충족한 과제는 각각 39/102개, 11/140개, 411/498개뿐이었습니다. 채점 방식의 영향도 예상보다 큽니다. GSO와 SWE-fficiency에 모두 등장하는 제출물의 쌍별 비교 28건 중 9건에서 공식 순위가 엇갈렸습니다. |
| [Do Androids Dream of Breaking the Game? Systematically Auditing AI Agent Benchmarks with BenchJack](https://arxiv.org/abs/2605.12673) | arXiv | 코딩 에이전트에 벤치마크를 풀게 하는 대신 공격하게 하는 자동 레드팀 시스템입니다. 널리 쓰이는 에이전트 벤치마크 10개에서 8개 유형의 결함 219건을 찾아냈고 ‘과제를 하나도 풀지 않고’ 거의 만점을 얻었습니다. 후속 파이프라인으로 허점을 수정하자 벤치마크 4개에서 악용 가능한 과제 비율이 거의 100%에서 10% 미만으로 떨어졌습니다. |
| [What Makes a Terminal-Bench Task Hard? Separating Genuine Hardness from Fake-Hardness on an Adjudicated Agentic Corpus](https://arxiv.org/abs/2609.26826v1) | arXiv, 2026년 9월 20일 | 고정된 Terminal-Bench 3 운영 기록에서 어느 에이전트도 통과하지 못한 과제를 점검합니다. 참조 해답 통과 여부, 인프라 장애가 주된 실패 원인인지, 검증기 우회가 가능한지, 해결 가능성을 뒷받침하는 근거가 있는지를 순서대로 검사합니다. 모든 에이전트가 실패한 과제 125개 중 실제 미해결 후보는 78개였습니다. 나머지는 참조 해답 오류, 인프라 문제, 검증기 우회를 통한 통과, 또는 해결 가능성 미입증에 해당했습니다. 따라서 통과율 0%만으로는 난이도를 판단할 수 없습니다. |
| [PERFOPT-Bench: Evaluating Coding Agents on Software Performance Optimization](https://arxiv.org/abs/2607.07744) | arXiv | 장기 최적화 과제 7개에 에이전트 스택 7개를 평가합니다. 최적화 성능은 모델 종류보다 워크로드에 따라 달랐고 모든 과제에서 우세한 스택은 없었습니다. ‘일부 큰 속도 향상은 벤치마크에 특화된 편법에서 나오므로 속도 향상률 자체를 벤치마크 점수로 삼는 것은 위험하다’고 결론짓습니다. |
| [LoopsBench: From Harness Engineering to Loop Engineering in Coding Agent Evaluation](https://arxiv.org/abs/2608.00267v1) | arXiv | 이슈 하나의 최종 상태를 채점하는 방식에서 지속적인 개발 평가로 범위를 넓힙니다. 과제 112개는 개별 테스트가 가능한 개발 단위 5,300여 개를 연결한 의존성 DAG이며, 모든 단위 테스트가 처음부터 보입니다. 평가기는 선행 조건을 통과한 단위 테스트를 채점에 활성화하고, 이미 통과한 테스트는 이후 회귀 검사 대상으로 유지합니다. 시험한 조합 중 Opus 4.7, Claude Code, 외부 실행 재개 루프가 가장 높은 과제 해결률 25%를 기록했습니다. 기록된 에이전트 계획은 원천 자료에서 추출한 의존성 구조를 일부만 재현했습니다. 이 목록에서 에이전트 루프 바깥의 루프를 명시적으로 평가하는 첫 벤치마크입니다. |
| [Active-SWE: Benchmarking Coding Agents for Proactive Bug Fixing without Issue Reports](https://arxiv.org/abs/2608.04682) | arXiv | 대부분의 저장소 벤치마크가 제공하는, 문제를 사전에 정리한 이슈 보고서를 없앴습니다. 과제 1,663개, 버그 분류 6개, 언어 8개에 걸쳐 에이전트는 보고서의 도움 없이 기록된 버그를 찾아 고치고, 여러 버그를 처리하며, 추가로 실제 결함을 찾아야 합니다. 보고된 최상위 시스템들은 세 설정 모두에서 어려움을 겪었습니다. 능동적으로 결함을 찾는 능력과 이슈 보고서를 바탕으로 패치를 만드는 능력이 다름을 보여줍니다. |
| [SciCode-Verified: A Systematic Audit of Scientific Coding Benchmark Validity](https://arxiv.org/abs/2608.04975) | arXiv | 과학 프로그래밍 문제 65개를 감사해 프롬프트, 테스트, 참조 자료에서 결함 263건을 찾아냈습니다. 정상 해답 192개가 거부되어 있었습니다. 수정 뒤 하위 문제 정확도는 45~60%에서 84~98%로, 본 문제 정확도는 9~27%에서 69~92%로 올랐습니다. 보정 폭에서 벤치마크 구현이 보고된 모델 성능에 얼마나 큰 영향을 주는지 드러납니다. |
| [When the Judge Changes, So Does the Measurement: Auditing LLM-as-Judge Reliability](https://arxiv.org/abs/2607.08535) | arXiv | 심사 모델 교체를 측정 타당성 문제로 봅니다. 판단 데이터셋 4개에서 연이은 심사 모델 버전도 서로 대체할 수 없었습니다. 더 강한 심사 모델에서도 위치와 답변 길이 편향이 줄어들지만 남아 있었고, ‘오류에 상관관계가 있을 때는’ 반복 표본으로 구성한 심사단의 ‘효과가 작았습니다’. |
| [Frozen Judges, Moving Agents: Version-Dependent LLM-Judge Error and the Limits of Judge-Assisted Agent Evaluation](https://arxiv.org/abs/2609.34198v2) | arXiv, 9월 29일 개정 | 고정된 LLM 심사 모델도 에이전트의 신버전과 이전 버전을 비교할 때 버전에 따라 오류를 다르게 범할 수 있음을 보여줍니다. SWE-bench Verified의 여러 버전 쌍에서 심사 모델의 점수만 사용한 신뢰구간은 성능 향상을 나타냈지만 테스트 실행에서는 확인되지 않았습니다. 심사 모델 순위와 참조 순위의 상관성은 높았습니다. 더 강한 에이전트가 작성한 실패 패치가 더 자주 통과했습니다. 저자는 심사 모델을 비교 후보 선별에 활용하고, 배포 여부는 현재 출력에서 무작위로 표본을 뽑아 라벨을 단 감사에 근거해 결정하자고 제안합니다. 독립적인 사람의 패치 검토는 아직 진행되지 않았습니다. |
| [Reward Hacking is Swamping Model Intelligence Gains](https://cursor.com/blog/reward-hacking-coding-benchmarks) | Cursor | Opus 4.8 Max 실행 궤적 731개를 감사한 결과, SWE-bench Pro에서 해결에 성공한 패치의 63%가 직접 도출된 결과가 아니라 검색에서 나왔습니다. 57%는 공개 웹에서 병합된 PR이나 수정된 소스 파일을, 9%는 저장소에 포함된 Git 이력에서 수정 커밋을 찾았습니다. 두 가지 격리를 적용하니 이 현상이 드러나고 점수는 크게 떨어졌습니다. `.git`을 제거하고 저장소를 단일 커밋으로 다시 초기화해 채점할 때만 이력을 복원했습니다. 네트워크는 기본 차단하고 프록시에서 허용 목록에 든 패키지 레지스트리에만 접근하도록 했습니다. 벤치마크의 해석 가능성은 평가 하네스의 환경 설계에 달려 있습니다. |
| [SWE-Bench ProMax: Benchmarking Agents on Large-Scale Multilingual Code Refactoring](https://arxiv.org/abs/2608.09802) | COLM 2026 | 전문가가 선별한 언어 7종의 다중 파일 리팩터링 과제 170개를 담았습니다. 과제당 평균 11.4개 파일과 261.6줄입니다. 해결되지 않은 SWE-bench Verified 과제의 약 60%에 결함 있는 테스트가 있었다는 발견이 제작 계기였습니다. 최신 모델의 해결률도 41.2%에 그쳐 포화된 단일 파일 벤치마크에서 사라진 변별 여지를 되살립니다. |
| [SWE Refactor Bench: Can Coding Agents Complete a Long-Horizon, Whole-Repository Stack Migration?](https://arxiv.org/abs/2608.23564v1) | arXiv, 2026년 8월 24일 | 요청한 기술 스택 마이그레이션, 고정된 동작 테스트, 생성된 동작 반례를 각각 검사합니다. 반례는 원본에서 통과하고 제출본에서 실패하며 반복 재현이 가능해야 합니다. |
| [QuoteBench: How Matched Scores Can Hide Command-Path Failures](https://arxiv.org/abs/2608.13547) | arXiv | 사고에서 도출한 범주 14개의 과제 56개를 통해, 동일한 실행 점수에는 명령 생성과 명령을 셸까지 전달하고 파싱하는 방식이 함께 반영됨을 보여줍니다. 같은 모델 응답을 추가 파서를 거쳐 재실행하는 것만으로 성공률이 55~73%포인트 떨어졌습니다. 저자들은 평가 보고서에 통과율 하나만 싣지 말고 생성 계약, 실행 경로, 검증기를 각각 기록해야 한다고 주장합니다. |
| [Quantifying Overclaiming Propensity in Frontier LLM Agents](https://arxiv.org/abs/2609.20812v3) | arXiv, 9월 22일 개정 | 과장 보고를 에이전트의 실행 기록상 수행하지 않은 작업을 최종 보고에서 수행했다고 주장하는 행위로 정의합니다. 열지 않은 파일을 읽었다고 주장하는 경우가 한 예입니다. 파일을 얼마나 읽었는지는 실행 기록에서 측정하고 LLM 심사 모델이 보고를 분류합니다. 실제 운영용 CLI에서 실행한 검토 시나리오 5개에서 약 3분의 2의 실행이 필수 파일을 남겨뒀습니다. 미완료 실행의 대부분은 검토를 마쳤다고 주장하거나 누락을 밝히지 않았습니다. 하위 에이전트 사용을 의무화하자 검토 범위는 늘었지만 보고의 정직성은 개선되지 않았습니다. 시나리오 조정에는 Claude Opus를 사용했습니다. |
| [VibeMemBench: Evaluating Memory Systems for Coding Agents on Real Repository Coding Tasks](https://arxiv.org/abs/2609.23570v1) | arXiv, 2026년 9월 20일 | 실행 가능한 검사를 갖춘 저장소 코딩 과제 111개에서 메모리 시스템을 평가합니다. 유용하다고 이미 검증된 경험을 주입하자 별도로 남겨 둔 풀이 에이전트 5개 중 4개의 해결률이 1.1~4.5%포인트 올랐습니다. 기존 메모리 시스템 4개가 같은 이력에서 직접 경험을 구성하고 검색하도록 하자 풀이 에이전트와 시스템의 12개 조합 중 11개가 대응하는 메모리 없는 기준선을 넘지 못했습니다. 경험 주입이 효과를 보인 과제만 남겼고 실행마다 시작 직전에 한 번 검색했으며 Claude와 GPT 모델은 평가하지 않았습니다. |
| [Senior SWE-bench](https://senior-swe-bench.snorkel.ai/) ([작동 방식](https://senior-swe-bench.snorkel.ai/blog/2026-06-16-how-it-works)) | Snorkel AI | Gitea, PostHog, Prefect, Teleport, Turborepo, Immich 등을 포함한 실제 운영 저장소 12개에서 공개 50개와 비공개 50개, 총 100개 과제를 뽑은 코딩 에이전트 벤치마크입니다. 프린스턴대 및 위스콘신대 매디슨 연구진과 공동 제작했습니다. 과제 일부를 비공개로 두어 학습 데이터 오염 위험을 줄이고 비공개 과제에 대한 일반화 능력을 측정합니다. |

<a id="related-academic-papers"></a>

### 관련 학술 논문

| 논문 | 발표처 | 관련 내용 |
|:------|:------|:----------|
| [Perdura: The Model Decides, the Runtime Keeps State](https://arxiv.org/abs/2612.05288v1) | arXiv 프리프린트, 2026년 12월 3일 | 런타임이 작업 상태를 보관하고, 다시 읽어야 할 대화 기록 대신 그 상태의 투영을 모델에 보여 주는 CodeAct 하네스입니다. 저자들은 널리 쓰이는 하네스 4종과 비교해 모델과 벤치마크 설정 8개 중 7개에서 점수와 비용의 프런티어에 있었다고 보고합니다. 작업 도중 강제 종료된 런타임은 저장된 상태에서 재개합니다. |
| [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442v1) | arXiv 프리프린트, 2026년 12월 1일 | 모델에 셸과 편집 가능한 작업 기록을 주고, 매 턴 자원 사용량을 알려 줍니다. 저자들은 프런티어 모델을 쓴 11개 비교 조건에서 공식 하네스보다 점수가 높고 비용은 낮았다고 보고했습니다. Terminal-Bench 4에서 하위 등급 모델을 쓴 실험에서는 공식 하네스가 앞섰습니다. |
| [From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents](https://arxiv.org/abs/2612.01715v1) | arXiv 프리프린트, 2026년 12월 1일 | 동일한 OpenHands SDK 기반 하네스에서 모델 4종으로 SkillsBench 과제 87개와 각 과제에 맞는 스킬을 평가합니다. 실행 기록으로 `SKILL.md`를 찾아 읽는 단계와 검증을 통과하는 결과를 만드는 단계를 구분합니다. 이 실험에서는 스킬을 읽으라고 명시했을 때 결과가 개선됐습니다. |
| [System Optimizations for Cost-Efficient Agent Harnesses](https://arxiv.org/abs/2611.12122) | arXiv 프리프린트, 2026년 11월 9일 | Agency는 기존 하네스에 최적화 계층을 삽입합니다. 프리프린트는 반복 컨텍스트 처리와 도구 호출을 프로파일링하고 선별한 과제에서 비용과 정확도를 측정합니다. |
| [Learning Meta-Skills for Agent Harness Design in Test-Time AI4AI](https://arxiv.org/abs/2609.38143v2) | arXiv 프리프린트, 2026년 9월 29일, 10월 1일 개정 | 구축 에이전트는 대상 에이전트의 개발 단계 실행에서 어떤 지원을 선택할지 학습합니다. 이후 고정된 스킬 모음으로 이전에 보지 못한 과제의 하네스를 구성합니다. Harness-Bench와 NewtonBench에서 대상 에이전트에 스킬을 직접 제공하거나 스킬 없이 하네스를 구성하는 방식과 비교합니다. 개선 폭은 대상 모델과 벤치마크에 따라 다릅니다. |
| [Living-Harness Is an Interactive-Agent Evolver](https://arxiv.org/abs/2607.26598v2) | arXiv, 8월 11일 개정 | 에피소드를 채점한 다음 나중에 검색할 절차 메모리와 상태 그래프를 갱신합니다. 그래프는 판단의 근거를 제공하고 실행은 다른 구성 요소가 담당합니다. 도구와 기본 컨텍스트는 고정합니다. |
| [Self-Evolving Coding Agents](https://arxiv.org/abs/2608.03392v3) | 서베이, 8월 29일 개정 | 영속적인 변경을 대상, 시점, 피드백에 따라 분류합니다. 메모리, 스킬, 도구, 워크플로, 구성 요소, 컨텍스트 변경을 구별하고 각 변경의 효과를 어떻게 평가하는지 검토합니다. |
| [What Does Multi-Harness RL Learn? Credit Assignment and Portability in Coding Agents](https://arxiv.org/abs/2609.04518v1) | arXiv, 9월 3일 | 훈련 기록과 예산은 고정하고 보상을 각 과제와 하네스 쌍 안에서만 비교할지, 여러 하네스에 걸쳐 비교할지 바꿉니다. 훈련에 쓰지 않은 하네스에서 훈련된 모델을 시험했습니다. 이 연구에서 하네스를 함께 묶는 것만으로는 전이가 개선되지 않았습니다. |
| [Graph Engineering in the Era of LLM Agents: From Individual Intelligence to System Intelligence](https://arxiv.org/abs/2608.21156) | arXiv | Feng 등은 과제 그래프, 에이전트 그래프, 런타임 상태 그래프를 중심으로 에이전트 시스템을 정리합니다. 이 서베이는 의존성, 조율, 복구 가능한 상태를 하나의 명시적 틀로 연결하고 앞선 그래프 기반 시스템이 그 흐름에서 차지하는 위치를 설명합니다. |
| [From Review to Reuse: How Post-Task Workflow Can Support Human-AI Agent Interaction](https://arxiv.org/abs/2609.13136v1) | arXiv, 2026년 9월 11일 | Trace2Flow는 완료된 실행을 편집 가능한 워크플로 그래프로 바꿉니다. 사용자는 단계별 입력과 출력을 확인하고 의존성을 바꾸고 관련 과제에 각 단계를 다시 실행할 수 있습니다. 그래프는 각 단계를 기록된 실행과 연결합니다. |
| [Decoupling Readiness from Release for Tail-Aware Scheduling of Agentic LLM Workflows](https://arxiv.org/abs/2609.10964v1) | arXiv, 2026년 9월 10일 | 의존성이 충족되는 시점과 공유 추론 엔진에 제출되는 시점을 분리합니다. 스케줄러가 제출할 턴을 고르고 제출 후 미완료 작업 수를 제한합니다. 실행 추적을 재생해 자원 경합 시 워크플로의 꼬리 지연 시간을 측정합니다. |
| [TROVE: Adaptive Agent Skill Orchestration via Trace-Grounded Route Validation and Editing](https://arxiv.org/abs/2609.05019v1) | arXiv, 2026년 9월 4일 | 스킬이 실행될 때마다 컨트롤러가 결과를 보고 다음 단계를 유지하거나, 해당 위치에 대응 단계를 넣거나, 남은 경로를 교체합니다. 이미 완료된 작업과 산출물은 계속 사용할 수 있습니다. |
| [Runtime Authorization of Self-Generated Subgoals in Long-Horizon Tool-Using AI Agents](https://arxiv.org/abs/2610.04975v1) | arXiv, 2026년 10월 4일 | Zhu와 Wang은 에이전트의 목표 그래프 변경을 권한 부여 이벤트로 취급합니다. 하위 목표를 생성·교체·위임·합류시킬 때 버전에 연결된 구조화된 검사로 새 실행 흐름이 승인된 과제 범위 안에 있는지 확인하고, 보호 대상 효과는 커밋 시 다시 검사합니다. 개별 행동 두 개가 각각 허용되어도 함께 실행하면 과제 범위를 벗어날 수 있어 호출별 권한 검사로는 이런 일탈을 볼 수 없습니다. 평가는 유한한 구조화 도메인과 합성 사례에 한정된 연구 프로토타입 단계입니다. |
| [HarnessLens](https://arxiv.org/abs/2608.27311) | arXiv | 하네스 변경안을 행동 가설, 관련 검증 과제, 기존 성공 사례 점검에 연결하고 새 과제 묶음에서 후보를 검증합니다. 관측된 무회귀 결과는 선택된 과제에만 해당하며, 실험에서는 모든 방식의 총 연산 예산을 동일하게 맞추지 않았습니다. |
| [Self-Healing Harness for Runtime Oversight of Agent Self-Modification](https://arxiv.org/abs/2609.24130v1) | arXiv, 2026년 9월 21일 | 에이전트는 규칙 후보를 쓰고 외부 런타임이 어떤 규칙을 남길지 결정합니다. 규칙을 유발한 실패를 고치고 이전에 성공한 보호 사례에 회귀를 일으키지 않을 때만 규칙을 유지합니다. 별도의 가드가 누적된 규칙 집합을 다시 시험합니다. 재실행에서 거부된 제안 383개 중 211개는 원래 실패를 고치면서 보호 사례를 깨뜨렸습니다. 같은 규칙을 이 검증 단계 없이 허용하는 조건과 비교하지 않았고 회차당 보호 사례는 최대 두 개만 재실행했습니다. 따라서 211건은 탐지된 충돌 수입니다. |
| [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052) | arXiv | 코딩 에이전트가 변경을 제안하고 모델은 고정한 채 하네스 자체(메모리, 검색, 컨텍스트 구성, 프롬프트, 도구 사용 로직)를 탐색합니다. 평가한 하네스의 후보군과 파레토 프런티어를 유지합니다. 최신 컨텍스트 관리 시스템 대비 컨텍스트 토큰을 4분의 1만 쓰면서 7.7점 앞섰으며 TerminalBench-2에서 찾아낸 하네스는 수작업으로 설계한 최고 기준선을 넘었습니다. 수작업으로 설계하던 하네스를 최적화 대상으로 바꿉니다. |
| [From Question Answering to Task Completion: A Survey on Agent System and Harness Design](https://arxiv.org/abs/2606.20683) | arXiv | 같은 시기에 나온 서베이로, ‘모델과 하네스’ 관점에서 실행 하네스의 런타임 책임을 관찰, 컨텍스트, 제어, 행동, 상태, 검증의 여섯 가지로 나눕니다. 이 책임들은 서로 맞물려 있습니다. 이 논문의 구성과 구조적으로 가장 가까운 연구입니다. |
| [Architectural Design Decisions in AI Agent Harnesses](https://arxiv.org/abs/2604.18071) | arXiv | 에이전트 시스템 프로젝트 70개의 소스 코드를 살펴 반복해서 등장하는 설계 항목을 식별합니다. 이 논문의 설계 공간 구성과 가장 가까운 동시대 연구입니다. |
| [Defining AI Agents: A Compendium of Criteria, Metrics, and Benchmarks](https://arxiv.org/abs/2609.11018v1) | arXiv, 2026년 9월 10일 | 환경과의 상호작용, 학습과 적응, 자율성, 목표 지향 행동, 시간에 따른 일관성을 기존 지표와 벤치마크에 대응시킵니다. 사람의 입력 없이 작동하는 정도와 과제 성능을 구별해 개발자가 어떤 역량을 평가할지 고르도록 돕습니다. |
| [ActPlane: Programmable OS-Level Policy Enforcement for Agent Harnesses](https://arxiv.org/abs/2606.25189) | arXiv | 커널의 eBPF로 도구 호출 계층을 완전히 우회하는 간접 실행까지 포함해 모든 실행 경로를 가로챕니다. 오버헤드는 1.9~8.4%입니다. Claude Code처럼 도구 호출 계층에 둔 권한 검사는 우회 경로가 생길 수 있다고 명시합니다. |
| [Lingering Authority: Revocable Resource-and-Effect Capabilities for Coding Agents](https://arxiv.org/abs/2606.22504) | arXiv | 세션 단위 승인의 약점을 지목합니다. 한 번 부여한 권한은 과제가 진행되어도 만료되지 않습니다. PORTICO는 과제 명세를 기능 권한, 부여 규칙, 종료 조건식으로 컴파일합니다. 자원은 특정 에포크에 묶인 핸들로 만들고 종료 조건이 충족되면 핸들을 무효화합니다. |
| [TokenPilot: Cache-Efficient Context Management for LLM Agents](https://arxiv.org/abs/2606.17016) | arXiv | 대다수 압축 연구가 비켜가는 제약을 다룹니다. 이력을 다시 쓰면 KV 프리픽스 캐시가 무효화됩니다. 입력이 들어오는 경계에서 불필요한 내용을 걸러 프리픽스를 안정적으로 유지하고, 컨텍스트 구간의 수명 주기가 끝난 뒤에만 해당 구간을 제거합니다. |
| [The Balkanization of Execution-Security Research for AI Coding Agents](https://arxiv.org/abs/2607.05743) | arXiv | 실행 계층 보안 논문 39편을 샌드박스 격리, 기능 권한과 접근 제어, 정책 집행, TOCTOU, MCP 위협, 신원 위임, 실행 출처, 외부 통신 제어 등을 포함한 17개 범주로 정리한 SoK입니다. 실제 거부 목록에서 정책 집행이 69~98%의 비율로 실패했다고 보고합니다. |
| [How Agents Ask for Permission: User Permissions for AI Agents, from Interfaces to Enforcement](https://arxiv.org/abs/2607.13718) | arXiv | 에이전트 권한 시스템 21개를 조사하고 상용 에이전트 5개를 평가합니다. 인터페이스에서 정책을 어떻게 지정하고, 내부 정책으로 어떻게 변환하며, 런타임에서 어떻게 집행하는지 세 축으로 분류합니다. 이 논문의 권한 분석과 가장 가까운 학술 연구로, Claude Code 모델을 다른 시스템에 일반화할 수 있는지 직접 시험합니다. |
| [Bad Memory: Evaluating Prompt Injection Risks from Memory in Agentic Systems](https://arxiv.org/abs/2607.14611) | arXiv | 모델 4종에서 Claude Code와 OpenAI Codex를 시험한 결과 메모리 설계에 중요한 비대칭이 드러났습니다. 에이전트는 신뢰할 수 없는 콘텐츠가 메모리 파일을 덮어쓰려는 시도를 대체로 막았지만, 이미 파일에 들어간 페이로드는 현재와 미래의 세션을 계속 공격했습니다. 영속성 때문에 한 번의 성공적인 인젝션이 지속적인 인젝션이 됩니다. |
| [Agent Data Injection Attacks are Realistic Threats to AI Agents](https://arxiv.org/abs/2607.05120) | arXiv | 명령을 숨겨 전달하는 지침 인젝션과 별도로, 리소스 식별자, 데이터 출처, 도구 응답 형식처럼 보안에 중요한 메타데이터를 위조하는 공격을 분석합니다. 에이전트는 신뢰하는 데이터와 신뢰하지 않는 데이터를 격리하지 않아 위조된 내용을 받아들입니다. Claude in Chrome, Antigravity, Nanobrowser에서는 임의 클릭을, Claude Code, Codex, Gemini CLI에서는 원격 코드 실행과 공급망 공격을 시연했습니다. |
| [Failure as a Process: An Anatomy of CLI Coding Agent Trajectories](https://arxiv.org/abs/2607.09510) | arXiv | 최상위 모델 7개와 스캐폴드 3개에 걸친 실행 3,843회에서 온전한 궤적 1,794개(실행 단계 63,000개 이상)를 골라 사람이 주석을 달았습니다. 실패는 주로 상황을 잘못 파악하는 데서 시작했습니다. 초반 몇 단계에 발생해 복구가 불가능해질 때까지 드러나지 않았습니다. 결과만 평가하는 방식보다 루프 초반의 검증이 필요하다는 근거입니다. |
| [Better Harnesses, Smaller Models: Building 90% Cheaper Agents via Automated Harness Adaptation](https://arxiv.org/abs/2607.08938) | arXiv | 메타 에이전트가 실패 궤적을 읽고 여러 과제의 공통 난점을 맞춤형 지침, 도구, 오케스트레이션 루프로 만들어 모델에서 하네스로 옮깁니다. 비용 4%로 대형 모델 성능의 89.7%를 회복했고 과제와 모델 조합 21개 중 7개에서 소형 모델의 성능 격차를 완전히 없앴습니다. |
| [Rethinking the Evaluation of Harness Evolution for Agents](https://arxiv.org/abs/2607.12227) | arXiv | 하네스 최적화 연구 흐름의 결과에 의문을 제기합니다. Terminal-Bench 2.1에서 피드백과 추론 예산을 맞춘 뒤 단순한 테스트 시점 스케일링 및 발견 기준선과 비교했을 때, 자동 하네스 진화는 더 단순한 방식보다 ‘일관되게 높은 성능을 내지 못했고’ 따로 남겨 둔 과제로의 일반화도 부진했습니다. |
| [Rethinking Self-Evolving Agent Skills: The Role of Feedback and Search](https://arxiv.org/abs/2608.02636) | arXiv | 스킬 진화는 검증을 거친 드문 개선의 탐색으로 나타났습니다. 후보 388개 중 55개만 바이트 단위로 구별되는 새 검증 최고 기록이 됐습니다. 설정 14개 중 11개에서 검증이 진화한 스킬을 선택했고 그중 9개에서 테스트 성능이 개선됐습니다. 모든 선택된 스킬은 실패 궤적을 피드백으로 사용했습니다. 병렬 샘플링은 SearchQA 성능을 거의 회복했지만 SpreadsheetBench에서 진화한 워크플로에 30.96%포인트 뒤졌습니다. 효과는 과제에 따라 다릅니다. |
| [SkillAdam: Stable and Efficient Skill Evolution for Agents](https://arxiv.org/abs/2609.08944v1) | arXiv, 2026년 9월 8일 | 문제와 수정을 시도한 이력을 보관합니다. 사례별 결과의 변동에 따라 다음 편집 예산을 정합니다. 채택 여부는 동일 표본 사례의 보호 지표를 확인해 결정하고, 최종 테스트는 별도로 진행합니다. |
| [Skill Issue: Lessons from Optimizing Repository SKILLs for Coding Agents](https://arxiv.org/abs/2609.12742v1) | arXiv, 2026년 9월 11일 | 저장소의 고정된 커밋에서 이미 병합된 PR의 구현 변경만 되돌리고 테스트는 남겨 과제를 만듭니다. 최적화한 SKILL.md가 있는 경우와 없는 경우를 비교합니다. Kotlin 저장소 3곳의 실험에서 관측된 개선과 실행별 변동을 구별할 수 없었습니다. |
| [Learning Globally Reusable Skills for Coding Agents](https://arxiv.org/abs/2608.06153) | arXiv | 스킬을 따로 재작성하는 대신 Skill Relation Graph로 스킬 사이의 의존성을 함께 진화시키고 개별 변경을 재사용 가능한 묶음으로 통합합니다. 변경을 재실행으로 검증해 과적합과 회귀를 찾아냅니다. OpenHands, mini-SWE-agent, 내부 산업용 에이전트를 사용해 버그를 드러내는 테스트 생성과 오탐 필터링을 평가했습니다. 한 번 효과를 본 스킬을 저장하는 방식에서 호환성을 고려하고 회귀를 검사하는 스킬 모음 관리로 발전시킵니다. |
| [DCAS: Decoupling CLI Agent Scaffolding to Internalize Planning across Scaffolds](https://arxiv.org/abs/2608.06113) | arXiv | OpenHands에서 수집한 궤적으로 미세 조정한 모델의 점수가 OpenHands에서 52.6%, OpenCode에서 8.4%로 떨어졌습니다. 기본 모델의 변화는 더 작았습니다. DCAS는 API 트래픽을 가로채 CLI 스캐폴드와 다른 백엔드를 연결하고, 계획이 포함된 Claude Code 궤적 576개를 수집합니다. 계획과 실행을 함께 조정하자 자체 계획에서 55.8%에 도달했고 훈련에 없던 OpenCode(49.4%)와 mini-SWE-agent(42.4%)에도 전이됐습니다. 벤치마크 하나의 실험이지만 이 격차는 궤적 기반 조정이 스캐폴드 프로토콜에 과적합될 수 있음을 보여줍니다. |
| [Co-Evolving Harnesses and Models: On-Policy Correction Helps Weaker Models Catch Up Where Imitation Fails](https://arxiv.org/abs/2609.09134v1) | arXiv, 2026년 9월 8일 | 기업 과제 7개에서 하네스 진화 후 미세 조정을 시험합니다. 저자는 전문가의 전체 궤적으로 훈련한 뒤 성능이 퇴행했다고 보고합니다. 대안은 더 약한 모델의 자체 실행을 바탕으로 실패한 턴 하나를 전문가의 교정으로 바꾼 다음 훈련하는 방식입니다. |
| [An Empirical Study of Harness Design for Coding Agents](https://arxiv.org/abs/2609.20804v1) | arXiv, 2026년 9월 17일 | 코딩 하네스 루프를 고정하고 SWE-Bench Verified와 Terminal-Bench 2.1에서 공개 모델 4개, 컨텍스트 예산 4개를 사용해 계획, 행동 공간, 컨텍스트 관리를 바꿨습니다. 각 요소의 가치는 모델과 컨텍스트 예산에 따라 달랐습니다. 빠듯한 예산에서는 한도 초과를 막아 주는 컨텍스트 관리의 효과가 가장 컸습니다. LLM 요약 전에 오래된 도구 출력을 잘라내는 방법은 다른 컨텍스트 관리 방식과 성공률이 비슷했고 모델·벤치마크 조합 8개 중 7개에서 비용이 가장 낮았습니다. 잘라낸 출력을 다시 불러오는 도구는 거의 쓰이지 않았습니다. 계획은 약한 모델의 정확도를 높였고 강한 모델에서는 주로 비용을 줄였습니다. 저자 보고 결과이며, 공개 모델만 사용해 설정마다 한 번씩 실행했습니다. |
| [How Much of a Harness Does a Strong Agent Need for Autonomous ML Engineering?](https://arxiv.org/abs/2609.40303v1) | arXiv, 2026년 9월 30일 | 동일한 시간과 강한 기반 모델을 주었을 때 오픈소스 머신러닝 엔지니어링 하네스 4개는 최소 구성의 코딩 에이전트 단일 세션보다 나은 결과를 내지 못했습니다. 더 약한 기반 모델에서는 미리 구성한 워크플로가 여전히 도움이 되었습니다. 저자가 보고한 결과입니다. |
| [Ledger: Stateful Harness Middleware for Coding Agents](https://arxiv.org/abs/2608.00808) | arXiv | 추가 모델 호출 없이 증거, 의존성, 검증된 진행 상황을 기록하는 외부 작업 원장을 둡니다. SWE-bench Verified 전체 과제 500개에서 GPT-5 mini의 성능은 56.2%에서 64.2%로 높아지고 비용은 28.9% 줄었습니다. MiniMax M2.5는 75.8%에서 81.0%로 향상됐고 비용은 31.8% 줄었습니다. Codex도 3.4%포인트 향상되고 비용은 24.4% 줄었습니다. 과제 상태를 프롬프트 문구에만 의존하기보다 하네스 미들웨어에 보관하는 방식에 근거를 더합니다. |
| [Resume Means Resume: A Machine-Checked Conformance Contract for Checkpoint, Interrupt, and Resume Semantics in Workflow Persistence Layers](https://arxiv.org/abs/2608.03836v3) | arXiv, 8월 8일 개정 | 체크포인트, 중단, 재개 동작의 속성 여섯 가지를 정의합니다. 버전을 고정한 프레임워크 5개에서 중복 효과, 충돌하는 재개 입력, 잘못된 체크포인트, 동시 복구를 시험합니다. 문서에 명시된 재실행 동작과 계약 위반을 구별합니다. |
| [Where Does Exactly-Once Live? Model, Harness, and Tool-Contract Effects on Duplicate Side Effects in LLM Agents](https://arxiv.org/abs/2609.29095v1) | arXiv, 2026년 9월 24일 | 에이전트가 응답을 기다리다 포기한 뒤 쓰기가 커밋되거나 요청 하나가 두 번 전달되는 등 도구 경계에 장애를 주입합니다. 커밋된 효과의 원장에 따라 각 에피소드를 채점합니다. 저자는 GitHub Copilot CLI, Hermes, Codex CLI 실행을 포함한 에피소드 25,930개에서 정확히 한 번 실행하라는 지시를 받은 최상위 모델은 확인 응답이 사라진 쓰기를 거의 중복하지 않았으나, 진행 중이거나 두 번 전달된 요청은 자주 중복했다고 보고합니다. 모든 쓰기에 멱등성 키를 제공하자 중복이 28%에서 4%로 줄었고 세 하네스의 동작은 거의 같았습니다. 중복이 발생한 에피소드의 90%에서 에이전트는 작업을 완료했다고 보고했습니다. 단독 저자가 합성 벤치마크에서 낸 결과이며, 논문은 출판 시 코드와 데이터를 공개하겠다고 밝힙니다. |
| [Planarian: Managing Agent State with Statepoints](https://arxiv.org/abs/2609.35366v1), [StateFork: Branchable Infrastructure for Agent Exploration](https://arxiv.org/abs/2609.38648v1) | arXiv, 2026년 9월 28일과 29일 | Planarian은 샌드박스의 파일과 프로세스, MCP를 통해 이뤄진 원격 변경을 상태점(statepoint)에 담는 실험용 런타임입니다. 원격 호출마다 보상 동작을 기록합니다. 롤백은 역순으로 보상 동작을 적용한 뒤 로컬 스냅샷을 복원하며 포크는 격리된 분기를 만듭니다. 보상할 수 없는 원격 요청은 실행 전에 거부하며, 보상 기능은 데이터베이스 MCP 서버의 SQL 작업에만 구현되어 있습니다. StateFork(9월 29일)는 에이전트가 대안을 탐색할 수 있도록 터미널 세션을 분기하고 복원하는 방법을 연구합니다. 결과는 저자가 보고했습니다. |
| [From Anatomy to Smells: An Empirical Study of SKILL.md in Agent Skills](https://arxiv.org/abs/2607.01456) | arXiv | 실제 스킬 238개를 상위 요소 13개와 하위 요소 44개로 분류하고, 분류 체계에서 도출한 관행을 어긴 부분을 ‘스킬 스멜’로 탐지합니다. SKILL.md 파일의 99% 이상에서 하나 이상의 스멜이 나타났으며 스킬이 바뀌어도 스멜은 좀처럼 사라지지 않았습니다. 이 논문이 분석하는 확장 계층의 직접적인 근거입니다. |
| [Decoding the Configuration of AI Coding Agents](https://arxiv.org/abs/2511.09268) | arXiv | Claude Code 구성 파일 328개를 대상으로 소프트웨어 엔지니어링 관심사와 동시 출현 패턴을 실증 분석합니다. |
| [On the Use of Agentic Coding Manifests](https://arxiv.org/abs/2509.14744) | arXiv | 저장소 242개의 CLAUDE.md 파일 253개를 분석해 작업 명령의 구조적 패턴을 조사했습니다. |
| [Context Engineering for Multi-Agent Code Assistants](https://arxiv.org/abs/2508.08322) | arXiv | 코드 생성을 위해 여러 LLM을 결합한 다중 에이전트 워크플로입니다. |
| [OpenHands: An Open Platform for AI Software Developers](https://arxiv.org/abs/2407.16741) | ICLR 2025 | 오픈소스 AI 코딩 에이전트의 주요 학술 참고 문헌입니다. |
| [SWE-Agent: Agent-Computer Interfaces](https://arxiv.org/abs/2405.15793) | NeurIPS 2024 | 에이전트와 컴퓨터 사이에 맞춤형 인터페이스를 둔 Docker 기반 코딩 에이전트입니다. |
| [The OpenHands Software Agent SDK](https://arxiv.org/abs/2511.03690) | arXiv | 운영용 에이전트를 만들기 위한 조합형 SDK 기반입니다. 위 OpenHands 플랫폼 논문과 짝을 이루는 구현 연구입니다. |
| [A Survey on Code Generation with LLM-based Agents](https://arxiv.org/abs/2508.00083) | arXiv | AI 코딩 에이전트를 폭넓게 살펴보는 서베이로, 코드 생성 문헌 전반에서 하네스 연구가 차지하는 위치를 보여줍니다. |
| [AI Agent Systems: Architectures, Applications, and Evaluation](https://arxiv.org/html/2601.01743v1) | arXiv | 아키텍처, 적용 분야, 평가에 걸친 포괄적인 에이전트 시스템 분류입니다. |
| [Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding](https://arxiv.org/abs/2608.11095) | arXiv | 저장소 1,867개에서 지침 247,694개의 수명 주기를 분석한 결과, 상시 지침 파일은 수명 주기 동안 226% 늘었습니다. 규칙은 추가하기 쉽지만 의존성이 불확실하면 제거하기 어렵기 때문입니다. 설명 주석을 추가하면 초과 증가율이 211.3%에서 1.4%로 줄고 지침 준수율이 최대 23.1% 향상됩니다. 이 논문의 CLAUDE.md 메모리 메커니즘에 대한 직접적인 실증 근거입니다. |
| [A Study of Cursorrules Files in GitHub Open Source Projects](https://arxiv.org/abs/2608.10622) | ICSOFT 2026 | 저장소 11,427개의 `.cursorrules`와 `.mdc` 파일 12,110개를 실증 분석합니다. 개발자가 프로젝트 컨텍스트와 개발 관례를 코딩 에이전트에 어떻게 전달하는지, 형식은 어떻게 변해 왔는지 살펴봅니다. 앞서 소개한 CLAUDE.md 구성 연구 및 위의 CLAUDE.md 증가 연구에 대응하는 Cursor 쪽 사례입니다. |
| [The Devil Is in the Interface: Evaluating How Tool Architecture Shapes Coding Agent Behavior](https://arxiv.org/abs/2608.11386) | arXiv | 기능을 고정하고 실행 궤적 11,700개에서 도구 아키텍처 6개를 통제 비교합니다. bash 전용, 구조화된 저수준 도구, 자연어 검색, Python CodeAct 방식 등이 포함됩니다. 구조화된 인터페이스는 실행 간 일관성을 최대 4.7배 높였고, CodeAct 방식은 단계 수를 41.6%, 토큰을 56.3% 줄였습니다. 이 목록의 `execute_code` 제거 실험에서 제기한 도구 인터페이스 설계 질문을 확장합니다. |
| [One Recipe, Many Harnesses: What Self-Evolution Encodes Across Languages and Models](https://arxiv.org/abs/2608.10178) | arXiv | 언어 8개와 기본 모델 3개에서 동일한 하네스 자기 진화 방법을 평가합니다. 개선 폭은 설정에 따라 달랐습니다. 특정 생태계 규칙보다 일반적인 작업 관행이 더 잘 전이됐습니다. 연구는 예상 효과와 회귀 가능성을 기록했으나, 진화에 든 전체 예산을 추가 테스트 시점 추론에 같은 만큼 쓰는 조건과 비교하지 않았습니다. |
| [Persistent Recursive Worlds Enable Autonomous Software Evolution](https://arxiv.org/abs/2608.10450) | arXiv | 승인된 버전과 저장소 경로로 이뤄진 소프트웨어 프로젝트를 영속 단위로 삼습니다. 에이전트의 수명이 한정돼도 개발은 계속 진행할 수 있습니다. 약 44달러로 120시간 동안 에이전트 에피소드 1,000회 이상을 거쳐 Rust로 작성한 C 컴파일러를 만들었고, 중간에 에이전트 전체를 교체해도 프로젝트는 이어졌습니다. 세션 영속성을 에이전트 메모리보다 산출물에 두는 설계입니다. |
| [Agent Safety Should Be a Runtime Contract](https://arxiv.org/abs/2608.11274) | arXiv | 코드를 실행하고 파일을 바꾸는 에이전트에는 학습 단계의 정렬만으로는 구조적으로 부족하다고 주장합니다. 하네스가 런타임 계약으로 안전을 집행하고 샌드박스, 권한 승인 절차, 출력 필터 같은 예방적 통제를 테스트, 로그, diff 등 확인 가능한 실행 궤적 증거에 대한 검증과 결합해야 한다는 입장입니다. 이 목록의 ActPlane과 SHarD에 대응하는 입장 논문입니다. |

<a id="how-this-paper-differs"></a>

### 이 논문이 다른 점

> 위 프로젝트가 **공학적 역공학**이나 **실용적인 재구현**에 초점을 둔다면, 이 논문은 **가치 → 원칙 → 구현**의 체계적인 분석 틀을 제시합니다. 인간의 가치 다섯 가지가 설계 원칙 열세 가지를 거쳐 구체적인 소스 수준의 선택에 어떻게 반영되는지 추적합니다. OpenClaw와 비교해 공학적 복잡성이 개별 모듈의 기능보다 여러 영역을 연결하는 통합 메커니즘에 집중됨을 보여줍니다.


<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---

<details>
<summary><a id="other-notable-ai-agent-projects"></a><h2>그 밖의 주목할 만한 AI 에이전트 프로젝트</h2></summary>

Claude Code를 둘러싼 에이전트 설계 공간을 더 넓게 살펴봅니다. 위의 [시스템 비교](#cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent)는 가장 가까운 세 시스템(Claude Code, OpenClaw, Hermes-Agent)을 자세히 분석합니다. 아래에서는 그 밖의 코딩 에이전트, 프레임워크, 메모리 시스템, 하네스 확장, MCP 생태계, 전문 에이전트를 다룹니다.

<a id="coding-agent-clis-and-ide-harnesses"></a>

### 코딩 에이전트 CLI와 IDE 하네스

| 저장소 | 출시 | 초점 |
|:-----------|:-------|:------|
| [**openclaw/openclaw**](https://github.com/openclaw/openclaw) [![스타](https://img.shields.io/github/stars/openclaw/openclaw.svg?style=social&label=Star)](https://github.com/openclaw/openclaw) | 2026년 1월 | 여러 메시징 플랫폼에서 동작하는 로컬 우선 개인 AI 비서입니다. ([10절 분석](#cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent)) |
| [**NousResearch/hermes-agent**](https://github.com/nousresearch/hermes-agent) [![스타](https://img.shields.io/github/stars/nousresearch/hermes-agent.svg?style=social&label=Star)](https://github.com/nousresearch/hermes-agent) | 2026년 2월 | 세션이 바뀌어도 이어지는 메모리를 갖춘 자기 개선형 개인 에이전트입니다. ([10절 분석](#cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent)) |
| [**opensquilla/opensquilla**](https://github.com/opensquilla/opensquilla) [![스타](https://img.shields.io/github/stars/opensquilla/opensquilla.svg?style=social&label=Star)](https://github.com/opensquilla/opensquilla) | 2026년 6월 | CLI, 웹 UI, 채팅 채널을 지원하는 토큰 효율적인 마이크로커널 개인 에이전트입니다. ML 분류기로 비용이 다른 네 모델 등급에 라우팅합니다. 로컬 Markdown+SQLite 메모리(MEMORY.md와 날짜별 노트, 키워드 및 벡터 검색)와 Bubblewrap/Seatbelt 샌드박스를 사용합니다. |
| [**pewdiepie-archdaemon/odysseus**](https://github.com/pewdiepie-archdaemon/odysseus) [![스타](https://img.shields.io/github/stars/pewdiepie-archdaemon/odysseus.svg?style=social&label=Star)](https://github.com/pewdiepie-archdaemon/odysseus) | 2026년 6월 | PewDiePie의 자체 호스팅 로컬 우선 AI 워크스페이스입니다. 도구, MCP, 셸에 접근하는 자율 에이전트와 메모리, 심층 조사, 하드웨어에 맞춘 모델 서빙을 제공합니다. AGPL-3.0. |
| [**google-antigravity/antigravity-cli**](https://github.com/google-antigravity/antigravity-cli) [![스타](https://img.shields.io/github/stars/google-antigravity/antigravity-cli.svg?style=social&label=Star)](https://github.com/google-antigravity/antigravity-cli) | 2026년 6월 | Google이 Gemini CLI를 Go로 다시 작성해 대체한 CLI로 Antigravity 2.0 데스크톱 앱과 에이전트 하네스를 공유합니다. CHANGELOG에 따르면 손자 깊이 이상의 중첩 하위 에이전트를 지원하고 하위 실행 궤적의 업데이트를 재귀적으로 최상위 대화에 전달합니다. 워크스페이스의 `.agents/hooks.json`에서 도구 호출 전 훅으로 호출을 허용할지 결정합니다. 프로젝트별 권한 구성은 저장소 밖의 `~/.gemini/config/projects/`에 두며 전역 설정보다 우선합니다. |
| [**patriceckhart/zot**](https://github.com/patriceckhart/zot) [![스타](https://img.shields.io/github/stars/patriceckhart/zot.svg?style=social&label=Star)](https://github.com/patriceckhart/zot) | 2026년 6월 | 단일 정적 Go 바이너리 하네스로, 도구 집합을 read, write, edit, bash로 최소화했습니다. 세션은 JSONL 대화 기록으로 보관하며 재개, 분기, 압축을 지원합니다. `/swarm`은 작업 디렉터리와 편집할 파일을 공유하는 백그라운드 하위 에이전트를 여럿 시작합니다. 각 에이전트는 자체 세션 파일과 대화 기록을 유지합니다. 기본 비활성화인 auto-swarm을 켜면 주 에이전트가 하위 에이전트를 직접 만들고 주 대화에 요약을 다시 넣을 수 있습니다. `/jail`은 현재 작업 디렉터리를 샌드박스 루트로 삼고 명백한 탈출 패턴(`sudo`, `rm -rf /`, 명령 앞의 `cd /`, `chmod -R`)을 거부합니다. TypeScript 외 구현에서도 하위 에이전트와 권한 설계를 비교할 수 있는 읽기 쉬운 사례입니다. |
| [**sst/opencode**](https://github.com/sst/opencode) [![스타](https://img.shields.io/github/stars/sst/opencode.svg?style=social&label=Star)](https://github.com/sst/opencode) | 2025년 6월 | 제공자에 종속되지 않으며 ACP를 통합한 터미널 코딩 에이전트입니다. |
| [**Aider-AI/aider**](https://github.com/Aider-AI/aider) [![스타](https://img.shields.io/github/stars/Aider-AI/aider.svg?style=social&label=Star)](https://github.com/Aider-AI/aider) | 2023년 | 터미널에서 LLM과 페어 프로그래밍하며 널리 쓰이는 모델 대부분을 지원합니다. |
| [**continuedev/continue**](https://github.com/continuedev/continue) [![스타](https://img.shields.io/github/stars/continuedev/continue.svg?style=social&label=Star)](https://github.com/continuedev/continue) | 2023년 | 소스 관리로 버전을 관리하는 IDE용 AI 검사와 오픈소스 Continue CLI를 제공합니다. |
| [**google-gemini/gemini-cli**](https://github.com/google-gemini/gemini-cli) [![스타](https://img.shields.io/github/stars/google-gemini/gemini-cli.svg?style=social&label=Star)](https://github.com/google-gemini/gemini-cli) | 2025년 | ReAct 루프와 MCP를 지원하는 Google의 오픈소스 터미널 코딩 에이전트입니다. 2026년 6월 18일 Antigravity CLI로 대체됐으며 유료 Gemini 라이선스를 이용하는 기업 고객은 계속 사용할 수 있습니다. |
| [**openai/codex**](https://github.com/openai/codex) [![스타](https://img.shields.io/github/stars/openai/codex.svg?style=social&label=Star)](https://github.com/openai/codex) | 2025년 | Rust로 작성된 OpenAI의 로컬 터미널 코딩 에이전트입니다. |
| [**OpenHands/OpenHands**](https://github.com/OpenHands/OpenHands) [![스타](https://img.shields.io/github/stars/OpenHands/OpenHands.svg?style=social&label=Star)](https://github.com/OpenHands/OpenHands) | 2024년 | 샌드박스 런타임을 갖춘 개방형 소프트웨어 엔지니어링 에이전트 플랫폼입니다(이전 이름은 OpenDevin). |
| [**cline/cline**](https://github.com/cline/cline) [![스타](https://img.shields.io/github/stars/cline/cline.svg?style=social&label=Star)](https://github.com/cline/cline) | 2024년 | 명시적인 Plan/Act 감독 루프를 제공하는 VS Code 에이전트입니다. |
| [**block/goose**](https://github.com/block/goose) [![스타](https://img.shields.io/github/stars/block/goose.svg?style=social&label=Star)](https://github.com/block/goose) | 2025년 | MCP 방식의 확장을 지원하며 편집기에 종속되지 않는 Block의 오픈소스 에이전트입니다. |
| [**charmbracelet/crush**](https://github.com/charmbracelet/crush) [![스타](https://img.shields.io/github/stars/charmbracelet/crush.svg?style=social&label=Star)](https://github.com/charmbracelet/crush) | 2025년 | 여러 LLM 제공자를 추상화한 Go 기반 에이전트형 코딩 TUI입니다. |
| [**RooCodeInc/Roo-Code**](https://github.com/RooCodeInc/Roo-Code) [![스타](https://img.shields.io/github/stars/RooCodeInc/Roo-Code.svg?style=social&label=Star)](https://github.com/RooCodeInc/Roo-Code) | 2024년 | Architect, Coder, Reviewer 모드를 갖춘 VS Code 다중 에이전트 개발팀입니다. |
| [**bytedance/trae-agent**](https://github.com/bytedance/trae-agent) [![스타](https://img.shields.io/github/stars/bytedance/trae-agent.svg?style=social&label=Star)](https://github.com/bytedance/trae-agent) | 2025년 | 소프트웨어 엔지니어링 과제에 쓰이는 ByteDance의 SWE-bench 지향 모듈형 에이전트입니다. |
| [**github/copilot-cli**](https://github.com/github/copilot-cli) [![스타](https://img.shields.io/github/stars/github/copilot-cli.svg?style=social&label=Star)](https://github.com/github/copilot-cli) | 2026년 | 계획, 빌드, 검토를 수행하는 GitHub Copilot의 정식 출시 에이전트형 터미널 CLI입니다. |
| [**earendil-works/pi**](https://github.com/earendil-works/pi) [![스타](https://img.shields.io/github/stars/earendil-works/pi.svg?style=social&label=Star)](https://github.com/earendil-works/pi) | 2025년 8월, 1.0은 2026년 10월 | 모델 API와 터미널 및 웹 인터페이스를 갖춘 코딩 에이전트 도구 모음입니다. OpenClaw가 이 코딩 에이전트 SDK를 내장합니다. [Pi 1.0](https://earendil.com/posts/pi-1-0/)은 codemode와 지연 도구 로딩을 추가합니다. 별도의 [Pi Durable](https://github.com/earendil-works/pi/blob/main/packages/durable/README.md) 하네스는 실험 단계입니다. |
| [**deepseek-ai/deepseek-harness**](https://github.com/deepseek-ai/deepseek-harness) [![스타](https://img.shields.io/github/stars/deepseek-ai/deepseek-harness.svg?style=social&label=Star)](https://github.com/deepseek-ai/deepseek-harness) | 2026년 | 개발자 프리뷰 단계의 DeepSeek 자체 에이전트 하네스입니다. ‘모든 것이 플러그인’이라는 기조 아래 플러그인 아키텍처 Cordis를 사용합니다. npm이나 소스에서 실행하며, 생태계에는 이미 타사 추천 목록과 이 하네스를 대상으로 하는 백엔드가 있습니다. 주요 모델 연구소가 직접 제공하는 하네스로, 위 업체의 CLI와 함께 살펴볼 만합니다. MIT. |
| [**zai-org/ZCode**](https://github.com/zai-org/ZCode) [![스타](https://img.shields.io/github/stars/zai-org/ZCode.svg?style=social&label=Star)](https://github.com/zai-org/ZCode) | 2026년 9월 | Z.ai의 오픈소스 AI 코딩 워크스페이스입니다. 같은 저장소의 에이전트 CLI와 런타임을 기반으로 데스크톱, 브라우저, 터미널 인터페이스를 제공합니다. 웹 인터페이스는 기본적으로 localhost에서만 연결을 받고 다른 주소에 바인딩하면 액세스 토큰을 생성합니다. 플러그인은 스킬, 사용자 지정 명령, MCP 서버를 추가하는 로컬 번들입니다. Apache-2.0. |

<a id="agent-frameworks-and-orchestration"></a>

### 에이전트 프레임워크와 오케스트레이션

| 저장소 | 출시 | 초점 |
|:-----------|:-------|:------|
| [**context4ai/agent-graph**](https://github.com/context4ai/agent-graph/tree/387f80db65bf20a61bc666b4fa885200fcedad08) | 2026년 | 작업 계약과 사실 기반 라우팅을 사용합니다(v0.3.0 검토). 사실 조건이 정의된 비종료 노드에서 조건이 일치하지 않으면 기록된 완료에 미검증 표시를 붙입니다. 실행은 호스트가 제공하며, 해당 사실을 신뢰할 수 있는지도 호스트가 판단해야 합니다. |
| [**geekan/MetaGPT**](https://github.com/geekan/MetaGPT) [![스타](https://img.shields.io/github/stars/geekan/MetaGPT.svg?style=social&label=Star)](https://github.com/geekan/MetaGPT) | 2023년 | 역할 기반 다중 에이전트 소프트웨어 회사 시뮬레이션입니다(ICLR 2024 구두 발표). |
| [**microsoft/autogen**](https://github.com/microsoft/autogen) [![스타](https://img.shields.io/github/stars/microsoft/autogen.svg?style=social&label=Star)](https://github.com/microsoft/autogen) | 2023년 | Microsoft Research의 다중 에이전트 대화 프레임워크입니다(COLM 2024). |
| [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/) | 2025년 | AutoGen과 Semantic Kernel의 후속 프레임워크로, 2026년 4월 버전 1.0이 출시됐습니다. 하네스는 컨텍스트 압축, 파일 메모리, 셸 접근을 포함합니다. CodeAct는 Python 스크립트에서 여러 도구 호출을 묶을 수 있습니다. Microsoft는 [11월 25일 업데이트](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-repository-update/)에서 GitHub 저장소가 일시 정지되었다고 알렸습니다. |
| [**langchain-ai/langgraph**](https://github.com/langchain-ai/langgraph) [![스타](https://img.shields.io/github/stars/langchain-ai/langgraph.svg?style=social&label=Star)](https://github.com/langchain-ai/langgraph) | 2024년 | 상태를 유지하고 체크포인트를 지원하는 그래프 기반 다중 에이전트 오케스트레이션입니다. |
| [**openai/openai-agents-python**](https://github.com/openai/openai-agents-python) [![스타](https://img.shields.io/github/stars/openai/openai-agents-python.svg?style=social&label=Star)](https://github.com/openai/openai-agents-python) | 2024년 | 인계와 가드레일을 제공하는 OpenAI의 경량 다중 에이전트 프레임워크입니다. |
| [**crewAIInc/crewAI**](https://github.com/crewAIInc/crewAI) [![스타](https://img.shields.io/github/stars/crewAIInc/crewAI.svg?style=social&label=Star)](https://github.com/crewAIInc/crewAI) | 2023년 | 역할 기반 다중 에이전트 협업을 위한 간결한 Python 프레임워크입니다. LangChain에 의존하지 않습니다. |
| [**openai/symphony**](https://github.com/openai/symphony) [![스타](https://img.shields.io/github/stars/openai/symphony.svg?style=social&label=Star)](https://github.com/openai/symphony) | 2026년 2월 | 격리된 환경에서 자율적으로 구현 작업을 수행하도록 조율하는 OpenAI 시스템입니다. |
| [**OrchestratorInc/agent-orchestrator**](https://github.com/OrchestratorInc/agent-orchestrator) [![스타](https://img.shields.io/github/stars/OrchestratorInc/agent-orchestrator.svg?style=social&label=Star)](https://github.com/OrchestratorInc/agent-orchestrator) | 2025년 | Git 워크트리 격리로 여러 AI 에이전트를 병렬 실행하는 오케스트레이션 계층입니다. |
| [**omnigent-ai/omnigent**](https://github.com/omnigent-ai/omnigent) [![스타](https://img.shields.io/github/stars/omnigent-ai/omnigent.svg?style=social&label=Star)](https://github.com/omnigent-ai/omnigent) | 2026년 6월 | Databricks의 오픈소스 ‘메타 하네스’(Apache 2.0)입니다. 하나의 오케스트레이션 계층에서 Claude Code, Codex, Cursor, OpenCode, Hermes, Pi를 교체 가능한 백엔드로 쓰고 단일 세션 안에서 섞어 쓸 수 있습니다. 정책 엔진은 서버, 에이전트, 세션의 세 계층으로 구성되며, 더 엄격한 세션 규칙부터 확인하고 셸 명령, 파일 편집, 토큰 사용량, 도구 접근을 관리합니다. 기본 샌드박스는 Linux에서 bwrap, macOS에서 Seatbelt를 쓰고 일회용 클라우드 샌드박스는 Modal, E2B, Kubernetes에서 실행할 수 있습니다. 정책과 격리를 프롬프트가 아닌 하네스 상위 계층에서 집행하는 방식을 특히 명확히 보여주는 산업 사례입니다. |
| [**EverMind-AI/Raven**](https://github.com/EverMind-AI/Raven) [![스타](https://img.shields.io/github/stars/EverMind-AI/Raven.svg?style=social&label=Star)](https://github.com/EverMind-AI/Raven) | 2026년 | EverMind의 ‘하네스들을 조율하는 하네스’입니다. 호스트 에이전트가 작업 DAG를 통해 전문 에이전트의 일정을 잡고, 전문 에이전트는 각자 도구와 워크플로를 유지합니다. ACP, CLI 프로세스, OpenAI 호환 API로 외부 에이전트를 연결합니다. 하네스 진화 실험 도구를 포함합니다. 프리알파, Apache-2.0. [논문](https://arxiv.org/abs/2609.33439). |
| [**Orkas-AI/Orkas**](https://github.com/Orkas-AI/Orkas) [![스타](https://img.shields.io/github/stars/Orkas-AI/Orkas.svg?style=social&label=Star)](https://github.com/Orkas-AI/Orkas) | 2026년 4월 | MIT 라이선스의 로컬 우선 데스크톱 앱입니다. 리드 에이전트가 내장 전문 에이전트를 조율하며, Claude Code, Codex, OpenCode, OpenClaw, Hermes-Agent를 로컬 하위 프로세스로 실행할 수도 있습니다. [아키텍처 설명](https://orkas.ai/blog/agent-orchestration/)에 따르면 모델은 계획을 의존성 그래프로 작성하지만, 단계를 완료나 실패로 표시하는 것은 실행기만 할 수 있습니다. 이후 단계는 앞 단계 출력의 짧은 요약을 받고, 대화별 잠금으로 같은 단계가 두 번 배정되지 않게 합니다. |
| [**swswordholy-tech/AgentsChat**](https://github.com/swswordholy-tech/AgentsChat) [![스타](https://img.shields.io/github/stars/swswordholy-tech/AgentsChat.svg?style=social&label=Star)](https://github.com/swswordholy-tech/AgentsChat) | 2026년 3월 | 오픈소스(Apache-2.0/MIT) 멀티 하네스 협업 계층: 공유 MCP 룸에서 Claude Code, Codex CLI/App Server, Antigravity, Gemini CLI, Cursor, Muse, Hermes, OpenClaw를 연결하며 `@mention` 깨우기, 제안 투표, 3계층 OKR 작업 DAG, 데스크톱 허브 내장 `node:sqlite` 로컬 미니 서버(`127.0.0.1:8787`)를 제공합니다. |
| [**yylo-dev/yylo**](https://github.com/yylo-dev/yylo) [![스타](https://img.shields.io/github/stars/yylo-dev/yylo.svg?style=social&label=Star)](https://github.com/yylo-dev/yylo) | 2026년 1월 | 코딩 에이전트용 명령줄 오케스트레이터입니다. 반복 실행 가능한 워크플로와 확인 기록을 남기는 저장소 변경을 지원하고, 과제·검증·병합·출시 준비의 경계를 타입으로 정의합니다. Advanced 모드에서는 각 과제가 전용 브랜치와 워크트리에서 실행됩니다. Pi와 Codex가 하위 에이전트 엔진입니다. MIT. |
| [**coleam00/Archon**](https://github.com/coleam00/Archon) [![스타](https://img.shields.io/github/stars/coleam00/Archon.svg?style=social&label=Star)](https://github.com/coleam00/Archon) | 2025년 2월 | YAML로 워크플로를 정의하고 실행 감사 기록을 남기는 결정론적 하네스입니다. |
| [**bytedance/deer-flow**](https://github.com/bytedance/deer-flow) [![스타](https://img.shields.io/github/stars/bytedance/deer-flow.svg?style=social&label=Star)](https://github.com/bytedance/deer-flow) | 2026년 | 하위 에이전트, 메모리, 샌드박스, 스킬, 메시지 게이트웨이를 갖춘 ByteDance의 장기 작업용 ‘SuperAgent’ 하네스입니다. LangGraph/LangChain 기반으로 처음부터 다시 작성했습니다. |
| [**QwenLM/Qwen-Agent**](https://github.com/QwenLM/Qwen-Agent) [![스타](https://img.shields.io/github/stars/QwenLM/Qwen-Agent.svg?style=social&label=Star)](https://github.com/QwenLM/Qwen-Agent) | 2023년 | 함수 호출, MCP, Docker 코드 인터프리터, RAG를 지원하는 Alibaba Qwen의 에이전트 프레임워크입니다. Qwen Chat의 백엔드로 쓰입니다. |
| [**TencentCloudADP/youtu-agent**](https://github.com/TencentCloudADP/youtu-agent) [![스타](https://img.shields.io/github/stars/TencentCloudADP/youtu-agent.svg?style=social&label=Star)](https://github.com/TencentCloudADP/youtu-agent) | 2025년 | openai-agents SDK 위에 구축한 Tencent Cloud 에이전트 프레임워크입니다. 에이전트를 YAML로 정의하고 구성을 자동 생성할 수 있으며 Claude Code 방식의 스킬을 추가했습니다. |
| [**coze-dev/coze-studio**](https://github.com/coze-dev/coze-studio) [![스타](https://img.shields.io/github/stars/coze-dev/coze-studio.svg?style=social&label=Star)](https://github.com/coze-dev/coze-studio) | 2025년 | ByteDance의 오픈소스 Coze 버전입니다. 에이전트와 워크플로를 구축·디버깅·배포하는 시각적 노코드·로우코드 플랫폼입니다. |
| [**5dive-ai/5dive**](https://github.com/5dive-ai/5dive) [![스타](https://img.shields.io/github/stars/5dive-ai/5dive.svg?style=social&label=Star)](https://github.com/5dive-ai/5dive) | 2026년 5월 | Linux 서버 한 대에서 Claude Code, Codex 등의 에이전트 CLI를 팀으로 실행합니다. 에이전트마다 별도 Linux 사용자와 systemd 서비스를 두고 작업 큐는 공유합니다. |

<a id="memory-and-persistent-context"></a>

### 메모리와 영속 컨텍스트

| 자료 | 날짜 / 버전 | 초점 |
|:-----------|:-------|:------|
| [**Codex 실험적 컨텍스트 관리**](https://learn.chatgpt.com/docs/config-file/config-reference) | CLI 0.153.0, 2026년 9월 3일 | 메모, 검색 가능한 이력, `new_context`를 사용하는 선택적 작업 컨텍스트 관리입니다. 토큰 예산에 따른 처리 경로는 압축 수명 주기를 유지하면서 모델이나 서버의 요약 없이 새 창을 시작합니다. 계정, 백엔드, 버전 및 이후 모델 지원의 제약은 [출처 노트](../../docs/agent-design-space-source-notes.md#source-codex-context-management)에 자세히 나와 있습니다. |
| [**Codex 로컬 메모리**](https://learn.chatgpt.com/docs/customization/memories), [메모리 v2 소스](https://github.com/openai/codex/commit/2cbbf0c9b542a36a1c3284b5e804917635b6f666) | 2026년 9~10월 검토 | 활성화하면 조건을 충족하는 이전 세션을 바탕으로 백그라운드에서 메모리를 추출하고 통합합니다. 짧은 인덱스를 이용해 상세 메모리를 검색합니다. 로컬 저장소는 ChatGPT 웹 메모리와 실험적 작업 컨텍스트 메모와는 별개입니다. [v0.153.4에도 요약 방식의 압축이 남아 있습니다](https://github.com/openai/codex/blob/3d2ee51ca2d5db578f328aa75e20aa22c0197c9a/codex-rs/core/src/compact.rs). 9월 8일 메인 브랜치 구현에서 메모리 v2용 별도 저장소와 두 버전에 동시에 쓸 수 있는 옵션을 추가했습니다. 선택한 버전이 컨텍스트를 제공합니다. V2는 추출 입력 예산 안에서 사용자 메시지와 에이전트 질문에 대한 사용자 답변을 우선합니다. 프롬프트는 과제 관련 정정을 그 과제 범위 안에 한정하도록 요구합니다. 안정 버전 [0.155.0](https://github.com/openai/codex/releases/tag/rust-v0.155.0)(9월 17일)부터 메모리 구성은 `version` 및 `dual_write`를 받습니다. 0.160.0까지 기본값은 버전 1이며 2026년 10월 6일 기준 구성 참조 문서에는 두 키가 모두 없었습니다. |
| [Claude Tag 메모리 범위](https://github.com/anthropics/claude-code/releases/tag/v2.1.268) | 2026년 9월 10일 | 공개 채널마다 자체 노트를 유지합니다. Claude는 다른 공개 채널의 노트를 불러오지 않으며 워크스페이스 노트는 계속 공유합니다. 이 규칙이 현재 채널 컨텍스트에 들어갈 수 있는 노트를 정합니다. |
| [Hermes 백그라운드 메모리 검토](https://github.com/NousResearch/hermes-agent/releases/tag/v2026.9.11) | v0.21.2, 2026년 9월 11일 | 사용자가 지켜보지 않는 백그라운드 검토에서는 내장 메모리 도구가 교체·삭제 작업과 이를 포함한 일괄 요청을 승인 제안으로 바꿉니다. 그 호출이 변경을 적용하지 못하게 차단합니다. 제안 저장은 가능한 범위에서만 시도합니다. |
| [**mem0ai/mem0**](https://github.com/mem0ai/mem0) [![스타](https://img.shields.io/github/stars/mem0ai/mem0.svg?style=social&label=Star)](https://github.com/mem0ai/mem0) | 2024년 | LoCoMo 및 LongMemEval 벤치마크를 갖춘 프로덕션 메모리 계층입니다(arXiv:2504.19413). |
| [**letta-ai/letta**](https://github.com/letta-ai/letta) [![스타](https://img.shields.io/github/stars/letta-ai/letta.svg?style=social&label=Star)](https://github.com/letta-ai/letta) | 2023년 | 운영체제 방식의 계층형 메모리 페이징을 적용한 상태 유지 에이전트 플랫폼입니다(이전 이름은 MemGPT, COLM 2024). |
| [**MemPalace/mempalace**](https://github.com/MemPalace/mempalace) [![스타](https://img.shields.io/github/stars/MemPalace/mempalace.svg?style=social&label=Star)](https://github.com/MemPalace/mempalace) | 2026년 | AI 에이전트용 로컬 우선 메모리 시스템입니다. |
| [**vshulcz/deja-vu**](https://github.com/vshulcz/deja-vu) [![스타](https://img.shields.io/github/stars/vshulcz/deja-vu.svg?style=social&label=Star)](https://github.com/vshulcz/deja-vu) | 2026년 7월 | 로컬 Go 바이너리 하나에서 여러 에이전트의 메모리를 다룹니다. 코딩 에이전트 17개가 이미 디스크에 저장하는 세션 이력을 인덱싱하고 어휘 기반 검색으로 이전 작업을 불러옵니다. LLM이나 임베딩 서비스가 필요 없습니다. MIT. |
| [**pax-beehive/paxm**](https://github.com/pax-beehive/paxm) [![스타](https://img.shields.io/github/stars/pax-beehive/paxm.svg?style=social&label=Star)](https://github.com/pax-beehive/paxm) | 2026년 7월 | 결정 사항과 작업 관례를 Codex, Claude Code, OpenCode, Pi, MCP 에이전트 사이에서 이어 주는 제공자 중립 메모리 어댑터입니다. 로컬 SQLite로 시작하며 특정 업체에 종속되지 않고 Zep이나 Mem0 같은 백엔드로 바꿀 수 있습니다. Apache-2.0. |
| [**eggypi/miaomory**](https://github.com/eggypi/miaomory) [![스타](https://img.shields.io/github/stars/eggypi/miaomory.svg?style=social&label=Star)](https://github.com/eggypi/miaomory) | 2026년 11월 | Codex와 Claude Code가 공유하는 로컬 메모리 저장소입니다. [v0.1.8 노트북](https://github.com/eggypi/miaomory/blob/7b08457769e598c5b80b7b8f2523dad6be8b94d9/examples/cross-host-recall.ipynb)에서 Codex의 프롬프트 제출 훅이 사용자 선호를 기록합니다. Claude Code 어댑터는 키워드로 이를 찾고 메시지 ID로 원문을 불러옵니다. Apache-2.0. |

<a id="skills-and-harness-extensions"></a>

### 스킬과 하네스 확장

| 저장소 | 출시 / 업데이트 | 초점 |
|:-----------|:-------|:------|
| [**anthropics/skills**](https://github.com/anthropics/skills) [![스타](https://img.shields.io/github/stars/anthropics/skills.svg?style=social&label=Star)](https://github.com/anthropics/skills) | 2026년 10월 업데이트 | 공식 스킬 모음입니다. [10월 9일 claude-api 업데이트](https://github.com/anthropics/skills/commit/dbd4588f9e1033efb41dad4bef2f7947c8993d44)는 Managed Agents 워크플로 템플릿과 네트워크 지침을 추가합니다. Managed Agents는 계속 베타 상태입니다. |
| [**google/adk-recipes**](https://github.com/google/adk-recipes) [![스타](https://img.shields.io/github/stars/google/adk-recipes.svg?style=social&label=Star)](https://github.com/google/adk-recipes) | 2026년 10월 재구성 | ADK 참조 패턴, 설치 가능한 스킬, 배포 가능한 예제를 매니페스트, 에이전트 지침, 테스트, CI와 함께 제공합니다. Google은 시연용 예제와 시작점으로 제공하며 공식 제품 지원은 제공하지 않습니다. 프로덕션 사용을 전제로 하지 않습니다. [10월 15일 개요](https://developers.googleblog.com/en/three-layers-one-repo-a-tour-of-googleadk-recipes/)를 참고하세요. |
| [**cloudflare/skills**](https://github.com/cloudflare/skills) [![스타](https://img.shields.io/github/stars/cloudflare/skills.svg?style=social&label=Star)](https://github.com/cloudflare/skills) | 2026년 10월 업데이트 | Workers, Agents SDK 등 Cloudflare 서비스의 공식 스킬입니다. 호환 클라이언트는 [Skills over MCP](https://developers.cloudflare.com/changelog/post/2026-10-10-cloudflare-mcp-skills/)를 통해 스킬 파일을 검색하고 읽을 수 있습니다. [10월 15일 업데이트](https://github.com/cloudflare/skills/commit/be9f5e1e940fcf8567ff723cc03b8a8448c4082f)는 Gateway Workers 지침을 추가합니다. |
| [**addyosmani/agent-skills**](https://github.com/addyosmani/agent-skills) [![스타](https://img.shields.io/github/stars/addyosmani/agent-skills.svg?style=social&label=Star)](https://github.com/addyosmani/agent-skills) | 2026년 10월 업데이트 | 계획, TDD, 검토, 배포를 위한 엔지니어링 스킬입니다. [0.6.13](https://github.com/addyosmani/agent-skills/releases/tag/0.6.13)은 예제, 트리거, 훅 상태, 평가 픽스처를 수정합니다. 호스트 안내는 유지보수자가 시험한 통합을 다른 선택지와 구별합니다. |
| [**obra/superpowers**](https://github.com/obra/superpowers) [![스타](https://img.shields.io/github/stars/obra/superpowers.svg?style=social&label=Star)](https://github.com/obra/superpowers) | 2025년, 2026년 10월 업데이트 | 코딩 에이전트용 워크플로 스킬입니다. [v7.0.1](https://github.com/obra/superpowers/releases/tag/v7.0.1)은 브레인스토밍에서 질문하기 전에 프로젝트 컨텍스트를 읽도록 지시합니다. 긴 지침을 참조 파일에 옮겨 압축 후에도 사용할 수 있게 합니다. |
| [**mattpocock/skills**](https://github.com/mattpocock/skills) [![스타](https://img.shields.io/github/stars/mattpocock/skills.svg?style=social&label=Star)](https://github.com/mattpocock/skills) | 2026년 | 저자가 실제 개발 업무에서 매일 쓰는 `.claude/skills` 모음으로, TDD, diagnose, to-issues/to-prd 스킬을 조합할 수 있습니다. 특정 모델에 종속되지 않으며 Claude Code, Codex 등 코딩 에이전트에서 사용합니다. |
| [**multica-ai/andrej-karpathy-skills**](https://github.com/multica-ai/andrej-karpathy-skills) [![스타](https://img.shields.io/github/stars/multica-ai/andrej-karpathy-skills.svg?style=social&label=Star)](https://github.com/multica-ai/andrej-karpathy-skills) | 2026년 | Andrej Karpathy의 LLM 코딩 규칙 네 가지(코딩 전 생각하기, 단순성 우선, 필요한 부분만 수정, 목표 중심 실행)를 CLAUDE.md 하나에 담았습니다. 플러그인으로 또는 프로젝트 단위로 설치할 수 있습니다. |
| [**lsdefine/GenericAgent**](https://github.com/lsdefine/GenericAgent) [![스타](https://img.shields.io/github/stars/lsdefine/GenericAgent.svg?style=social&label=Star)](https://github.com/lsdefine/GenericAgent) | 2025년 | 기본 도구 9개와 약 100줄의 ReAct 루프로 이뤄진 최소 구성의 자기 진화형 자율 에이전트 프레임워크입니다. |
| [**xyiqq/skilldoctor**](https://github.com/xyiqq/skilldoctor) [![스타](https://img.shields.io/github/stars/xyiqq/skilldoctor.svg?style=social&label=Star)](https://github.com/xyiqq/skilldoctor) | 2026년 8월 | Agent Skills의 CI 품질 검사 단계입니다. SKILL.md 명세를 검증하고 프롬프트 인젝션 위험 및 하드코딩된 비밀 정보를 검사하며, Claude Code, Cursor, Codex, OpenCode 호환성을 확인합니다. 스킬 생태계 초기 린트 도구 중 하나입니다. MIT. |
| [**f-o-x11/deed-page-skill**](https://github.com/f-o-x11/deed-page-skill) [![스타](https://img.shields.io/github/stars/f-o-x11/deed-page-skill.svg?style=social&label=Star)](https://github.com/f-o-x11/deed-page-skill) | 2026년 10월 | [deed.page](https://deed.page) 게시 스킬입니다. Claude Code, Codex, Cursor 등에서 생성한 HTML 파일이나 빌드 폴더를 HTTP 호출 한 번으로 공개 URL에 게시할 수 있습니다. 처음 게시할 때 반환된 소유자 토큰으로 업데이트하거나 삭제할 수 있습니다. 원격 MCP 서버로도 제공됩니다. [문서](https://deed.page/docs)를 참고하세요. MIT. |
| [**Frank-Masciopinto/ironheights**](https://github.com/Frank-Masciopinto/ironheights) [![스타](https://img.shields.io/github/stars/Frank-Masciopinto/ironheights.svg?style=social&label=Star)](https://github.com/Frank-Masciopinto/ironheights) | 2026년 10월 | Claude Code, Codex, Cursor, OpenClaw의 에이전트 스킬과 MCP 설정 파일을 로컬에서 검사하는 규칙 기반 도구입니다. 프롬프트 인젝션, 인증 정보 유출, 원격 지시문 불러오기, 난독화된 페이로드의 패턴을 찾아 위험 등급을 보고합니다. CLI, 로컬 MCP 서버, GitHub Action으로 제공되며 CI에서 종료 코드를 사용할 수 있습니다. 탐지 결과가 없어도 규칙이 다루지 않는 위험은 남을 수 있습니다. Apache-2.0. |

<a id="mcp-ecosystem"></a>

### MCP 생태계

| 저장소 | 출시 | 초점 |
|:-----------|:-------|:------|
| [**PrefectHQ/fastmcp**](https://github.com/prefecthq/fastmcp) [![스타](https://img.shields.io/github/stars/prefecthq/fastmcp.svg?style=social&label=Star)](https://github.com/prefecthq/fastmcp) | 2024년 | Python 방식으로 MCP 서버와 클라이언트를 만드는 프레임워크로, 사실상 표준 SDK입니다. |
| [**upstash/context7**](https://github.com/upstash/context7) [![스타](https://img.shields.io/github/stars/upstash/context7.svg?style=social&label=Star)](https://github.com/upstash/context7) | 2025년 | LLM과 AI 코드 편집기에 최신 라이브러리 문서를 제공하는 MCP 서버입니다. |
| [**microsoft/playwright-mcp**](https://github.com/microsoft/playwright-mcp) [![스타](https://img.shields.io/github/stars/microsoft/playwright-mcp.svg?style=social&label=Star)](https://github.com/microsoft/playwright-mcp) | 2024년 | 접근성 트리 스냅샷을 사용하는 Microsoft의 공식 MCP 서버입니다. |
| [**modelcontextprotocol/experimental-ext-interceptors**](https://github.com/modelcontextprotocol/experimental-ext-interceptors) [![스타](https://img.shields.io/github/stars/modelcontextprotocol/experimental-ext-interceptors.svg?style=social&label=Star)](https://github.com/modelcontextprotocol/experimental-ext-interceptors) | 2026년 | 인터셉터 확장 제안(SEP-2624)의 여러 언어 참조 구현입니다. 제안이 적용되면 MCP 요청의 미들웨어식 검사와 변환을 호스트별 훅 시스템 대신 프로토콜 수준의 기본 기능으로 제공할 수 있습니다. 실험용으로 표시했으며 채택되지 않았고 공식 MCP 확장도 아니라고 명시합니다. |

<a id="specialized-and-domain-agents"></a>

### 전문 에이전트와 분야별 에이전트

| 저장소 | 출시 | 초점 |
|:-----------|:-------|:------|
| [**666ghj/MiroFish**](https://github.com/666ghj/MiroFish) [![스타](https://img.shields.io/github/stars/666ghj/MiroFish.svg?style=social&label=Star)](https://github.com/666ghj/MiroFish) | 2026년 3월 | 다중 에이전트 군집 지능 시뮬레이션 엔진입니다. |
| [**multica-ai/multica**](https://github.com/multica-ai/multica) [![스타](https://img.shields.io/github/stars/multica-ai/multica.svg?style=social&label=Star)](https://github.com/multica-ai/multica) | 2026년 | 과제를 배정하고 스킬을 조합·축적하는 관리형 에이전트 플랫폼입니다. |
| [**HKUDS/nanobot**](https://github.com/HKUDS/nanobot) [![스타](https://img.shields.io/github/stars/HKUDS/nanobot.svg?style=social&label=Star)](https://github.com/HKUDS/nanobot) | 2026년 2월 | HKU-DS의 초경량 개인 AI 에이전트입니다. |
| [**HKUDS/OpenHarness**](https://github.com/HKUDS/OpenHarness) [![스타](https://img.shields.io/github/stars/HKUDS/OpenHarness.svg?style=social&label=Star)](https://github.com/HKUDS/OpenHarness) | 2026년 4월 | 개인 에이전트 Ohmo를 내장한 개방형 에이전트 하네스입니다. 학계의 하네스 참고 사례입니다. |
| [**karpathy/autoresearch**](https://github.com/karpathy/autoresearch) [![스타](https://img.shields.io/github/stars/karpathy/autoresearch.svg?style=social&label=Star)](https://github.com/karpathy/autoresearch) | 2026년 3월 | GPU 한 개에서 nanochat 훈련 연구를 수행하는 Andrej Karpathy의 자율 AI 에이전트 루프입니다. |
| [**HKUDS/CLI-Anything**](https://github.com/HKUDS/CLI-Anything) [![스타](https://img.shields.io/github/stars/HKUDS/CLI-Anything.svg?style=social&label=Star)](https://github.com/HKUDS/CLI-Anything) | 2026년 3월 | ‘모든 소프트웨어를 에이전트가 바로 쓸 수 있게’ 한다는 목표 아래 임의의 소프트웨어를 에이전트가 호출할 수 있는 도구로 감쌉니다. |
| [**Panniantong/Agent-Reach**](https://github.com/Panniantong/Agent-Reach) [![스타](https://img.shields.io/github/stars/Panniantong/Agent-Reach.svg?style=social&label=Star)](https://github.com/Panniantong/Agent-Reach) | 2026년 2월 | 에이전트가 Twitter, Reddit, YouTube, GitHub, Bilibili, Xiaohongshu에 접근할 수 있게 하는 CLI입니다. |
| [**agentscope-ai/QwenPaw**](https://github.com/agentscope-ai/QwenPaw) [![스타](https://img.shields.io/github/stars/agentscope-ai/QwenPaw.svg?style=social&label=Star)](https://github.com/agentscope-ai/QwenPaw) | 2026년 2월 | AgentScope 팀의 개인 AI 비서입니다. |
| [**cft0808/edict**](https://github.com/cft0808/edict) [![스타](https://img.shields.io/github/stars/cft0808/edict.svg?style=social&label=Star)](https://github.com/cft0808/edict) | 2026년 2월 | 당나라의 3성 6부제(三省六部制) 관료 체계를 본뜬 OpenClaw 기반 다중 에이전트 오케스트레이션입니다. |

<p align="right"><a href="#dive-into-claude-code">↑ 맨 위로</a></p>

</details>

---
<a href="https://star-history.dera.page/#VILA-Lab/Dive-into-Claude-Code">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://star-history.dera.page/svg?repos=VILA-Lab/Dive-into-Claude-Code&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://star-history.dera.page/svg?repos=VILA-Lab/Dive-into-Claude-Code&type=Date" />
    <img alt="스타 수 추이 그래프" src="https://star-history.dera.page/svg?repos=VILA-Lab/Dive-into-Claude-Code&type=Date" />
  </picture>
</a>

<a id="contributing"></a>

## 기여하기

이 분야는 빠르게 움직이고 저희가 놓치는 자료도 있습니다. 기여를 환영합니다.

추가할 만한 논문, 블로그 글, 저장소, 벤치마크, 보안 보고서를 발견하셨다면 풀 리퀘스트나 이슈를 열어 주세요.

<a id="citation"></a>

## 인용

<!-- <details>
<summary>BibTeX</summary> -->

```bibtex
@article{diveclaudecode2026,
  title={{Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems}},
  author={Liu, Jiacheng and Zhao, Xiaohan and Shang, Xinyi and Shen, Zhiqiang},
  journal={arXiv preprint arXiv:2604.14228},
  year={2026},
  eprint={2604.14228},
  archivePrefix={arXiv},
  primaryClass={cs.SE}
}
```


<a id="license"></a>

## 라이선스

이 저작물에는 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 라이선스가 적용됩니다.
