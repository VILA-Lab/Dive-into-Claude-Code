# Claude Code を深く理解する

<p align="center">
  <a href="../../README.md">English</a> | <a href="../../README_zh.md">中文</a> | <a href="./README_ko.md">한국어</a> | <b>日本語</b> | <a href="./README_ru.md">Русский</a> | <a href="./README_vi.md">Tiếng Việt</a> | <a href="./README_ar.md">العربية</a>
</p>

このリポジトリでは、Claude Code v2.1.88 のソースコードをもとに、AI エージェントの仕組みを解説します。モデルが次の行動を選び、周辺の仕組みであるハーネスがツールの呼び出し、権限の確認、コンテキストの管理、セッションの復旧を担います。

このページは日本語の概要です。詳しいアーキテクチャ分析と資料一覧は英語版と中国語版にあります。

## 読み進め方

- [論文 v3](https://arxiv.org/abs/2604.14228v3)：階層構造、エージェントループ、権限、セッションの復旧を説明します。
- [エージェント設計ガイド](../build-your-own-agent.md)（[中国語](../build-your-own-agent_zh.md)）：推論をどこで行うか、どこまで権限を与えるか、コンテキスト、拡張、サブエージェント、セッションをどう扱うかを整理します。
- [11 月 27 日の資料ノート](../agent-design-space-source-notes.md#refresh-2026-11-27)（[中国語](../agent-design-space-source-notes_zh.md#refresh-2026-11-27)）：各項目の出典と適用条件を確認できます。

## 2026 年 11 月の主な動き

- [Code Mode](https://code.claude.com/docs/en/code-mode) は Claude Code v2.1.323 で、任意で有効にできる実験機能として導入されました。1 本の JavaScript スクリプトで複数のツールを呼び出し、必要な結果だけをモデルに返せます。各ツールの権限ルールとフックは引き続き適用されます。
- [Skills over MCP](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) は公開ベータです。対応するサーバーがツールとスキルを提供し、Claude が必要に応じてスキルを読み込みます。発表時点では、ファイルのアップロードは今後の提供予定でした。
- [Claude Ship](https://claude.com/resources/articles/introducing-claude-ship) では、GitHub の PR レビュー、修正、リポジトリのルールに基づく承認を別々の工程として扱います。PR Steward と Claude Approvals はベータです。既存のブランチ保護と必須チェックは引き続き適用されます。
- [セルフホスト版 Managed Agents](https://claude.com/resources/articles/self-hosted-claude-managed-agents) は非公開ベータです。ハーネス、セッション履歴、認証情報の保管庫を実行用サンドボックスの外に置きます。[外部サンドボックスの試作](https://blog.primeradiant.com/external-sandboxes-for-coding-agents/)では、エージェントはホストに残し、コマンドを別の Linux 環境で実行します。
- [FrontierHarness Eval v1.1](https://runta.com/blog/introducing-frontierharness-eval-v1-1/) は、同じターミナル課題を使い、ハーネスとモデルの組み合わせごとに合格率、費用、実行時間を比較します。結果は評価時の構成、課題、料金に基づきます。
- [Satya Nadella のインタビュー](https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes)では生成コードの独立した検証を、[Thariq Shihipar のインタビュー](https://latent.space/p/the_revolution_vs_the_renaissance_thariq_shihipar_openai/)では設計者が定義した選択肢からモデルが行動を選ぶ仕組みを取り上げています。

論文の分析対象は Claude Code v2.1.88 です。上記の資料は、その後の製品アップデートや関連する設計・評価の事例を扱います。
