# Claude Code 깊이 읽기

<p align="center">
  <a href="../../README.md">English</a> | <a href="../../README_zh.md">中文</a> | <b>한국어</b> | <a href="./README_ja.md">日本語</a> | <a href="./README_ru.md">Русский</a> | <a href="./README_vi.md">Tiếng Việt</a> | <a href="./README_ar.md">العربية</a>
</p>

이 저장소는 Claude Code v2.1.88의 소스 코드를 바탕으로 AI 에이전트가 어떻게 동작하는지 설명합니다. 모델이 다음 행동을 고르면, 주변 시스템인 하네스가 도구 호출, 권한 확인, 컨텍스트 관리, 중단된 세션의 복구를 맡습니다.

이 페이지는 한국어 요약입니다. 상세한 아키텍처 분석과 자료 목록은 영어판과 중국어판에서 볼 수 있습니다.

## 어디서부터 읽을까요?

- [논문 v3](https://arxiv.org/abs/2604.14228v3): 계층 구조, 에이전트 루프, 권한과 세션 복구를 살펴봅니다.
- [에이전트 설계 가이드](../build-your-own-agent.md) ([중국어](../build-your-own-agent_zh.md)): 어느 구성 요소에서 추론을 수행할지, 권한을 어떻게 제한할지, 컨텍스트·확장·하위 에이전트·세션을 어떻게 관리할지 정리합니다.
- [11월 27일 자료 노트](../agent-design-space-source-notes.md#refresh-2026-11-27) ([중국어](../agent-design-space-source-notes_zh.md#refresh-2026-11-27)): 각 항목의 출처와 적용 조건을 확인할 수 있습니다.

## 2026년 11월 주요 소식

- [Code Mode](https://code.claude.com/docs/en/code-mode)는 Claude Code v2.1.323에서 선택적으로 켤 수 있는 실험 기능으로 도입됐습니다. 하나의 JavaScript 스크립트에서 여러 도구를 호출하고 필요한 결과만 모델에 반환할 수 있습니다. 각 도구의 권한 규칙과 훅은 계속 적용됩니다.
- [Skills over MCP](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)는 공개 베타입니다. 호환 서버가 도구와 함께 스킬을 제공하면 Claude가 필요할 때 불러옵니다. 발표 당시 파일 업로드는 추후 제공할 기능으로 안내됐습니다.
- [Claude Ship](https://claude.com/resources/articles/introducing-claude-ship)에서는 GitHub PR의 검토, 수정, 저장소 정책에 따른 승인을 별도 단계로 처리합니다. PR Steward와 Claude Approvals는 베타이며, 브랜치 보호 규칙과 필수 검사는 그대로 적용됩니다.
- [자체 호스팅 Managed Agents](https://claude.com/resources/articles/self-hosted-claude-managed-agents)는 비공개 베타입니다. 하네스, 세션 기록, 인증 정보 보관소는 실행 샌드박스 밖에 둡니다. [외부 샌드박스 프로토타입](https://blog.primeradiant.com/external-sandboxes-for-coding-agents/)은 에이전트를 호스트에 두고 명령을 별도 Linux 환경에서 실행합니다.
- [FrontierHarness Eval v1.1](https://runta.com/blog/introducing-frontierharness-eval-v1-1/)은 같은 터미널 과제에서 하네스와 모델 조합별 통과율, 비용, 실행 시간을 비교합니다. 이 결과는 평가에 사용한 구성과 과제, 당시의 요금을 기준으로 합니다.
- [Satya Nadella 인터뷰](https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes)는 생성된 코드의 독립 검증을 다룹니다. [Thariq Shihipar 인터뷰](https://latent.space/p/the_revolution_vs_the_renaissance_thariq_shihipar_openai/)에서는 모델이 설계자가 정한 행동 후보 중에서 선택하도록 하는 방식을 논의합니다.

논문의 분석 대상은 Claude Code v2.1.88입니다. 위 자료는 이후의 제품 업데이트와 관련 설계·평가 사례를 다룹니다.
