<a id="dive-into-claude-code"></a>

# Claude Codeを深掘りする

*現在と未来のAIエージェントシステムの設計空間*

<p align="center">
  <img src="../../assets/main_structure.png" width="85%" alt="Claude Codeのシステム構成の全体像">
</p>

<p align="center">
  <a href="https://arxiv.org/pdf/2604.14228v3"><img src="https://img.shields.io/badge/Paper-PDF-blue.svg?logo=adobeacrobatreader&logoColor=white" alt="論文"></a>
  <a href="https://arxiv.org/abs/2604.14228"><img src="https://img.shields.io/badge/arXiv-2604.14228-b31b1b.svg" alt="arXiv"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-CC--BY--NC--SA--4.0-lightgrey.svg" alt="ライセンス"></a>
  <a href="https://github.com/VILA-Lab/Dive-into-Claude-Code/stargazers"><img src="https://img.shields.io/github/stars/VILA-Lab/Dive-into-Claude-Code?style=social" alt="スター"></a>
  <a href="#contributing"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="プルリクエスト歓迎"></a>
</p>

<p align="center">
  <a href="../../README.md">English</a> | <a href="../../README_zh.md">中文</a> | <a href="./README_ko.md">한국어</a> | <b>日本語</b> | <a href="./README_ru.md">Русский</a> | <a href="./README_vi.md">Tiếng Việt</a> | <a href="./README_ar.md">العربية</a> | <a href="./README_es.md">Español</a> | <a href="./README_pt.md">Português (Brasil)</a>
</p>

> **Claude Code（v2.1.88、TypeScriptファイル約1,900件、コード約51万2,000行）のアーキテクチャをソースコードから網羅的に分析し、コミュニティによる主な解説、エージェント開発者向けの設計ガイド、システム間の比較をまとめました。**

> [!TIP]
> **要約:** コミュニティによるClaude Code v2.1.88のソース分析では、AIの意思決定ロジックを実装するコードは約1.6%と推定されています。残りの98.4%は、権限、コンテキスト管理、ツールの振り分け、障害からの復旧など、運用を支える基盤です。エージェントループ自体は単純な `while` ループです。このリポジトリと設計ガイドでは、ループを取り巻く基盤に焦点を当てます。

---

<a id="table-of-contents"></a>

## 目次

**論文の内容**

- [🌟 主なポイント](#key-highlights)
- [📖 読み方ガイド](#reading-guide)
- [🏗️ アーキテクチャの概要](#architecture-at-a-glance)
- [🧭 価値観と設計原則](#values-and-design-principles)
- [🔄 エージェントのクエリループ](#the-agentic-query-loop)
- [🛡️ 安全性と権限](#safety-and-permissions)
- [🧩 拡張性](#extensibility)
- [🧠 コンテキストとメモリ](#context-and-memory)
- [👥 サブエージェントへの委任](#subagent-delegation)
- [💾 セッションの永続化](#session-persistence)

**論文以外の内容**

- [🛰️ エージェント設計の新たな動き](#new-signals-in-the-agent-design-space)
- [🛠️ AIエージェントを自作するための設計ガイド](#build-your-own-ai-agent-a-design-guide)
- [⚖️ Claude Code、OpenClaw、Hermes-Agentの比較](#cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent)
- [🔎 設計上の問いから資料を探す](#find-resources-by-design-question)
- [🌐 コミュニティのプロジェクトと研究](#community-projects--research)
- [🚀 その他の注目すべきAIエージェントプロジェクト](#other-notable-ai-agent-projects)
- [🤝 コントリビューション](#contributing)
- [🔖 引用](#citation)

---

<a id="key-highlights"></a>

## 主なポイント

- **小さな意思決定ループ。** コミュニティの推定では、分析対象のコードに占めるAIの意思決定ロジックは約1.6%です。権限の確認やコンテキスト管理、障害からの復旧は、はるかに規模の大きい基盤層に含まれます。
- **5つの価値観 → 13の原則 → 実装。** あらゆる設計上の判断は、人間の決定権、安全性、信頼性、能力、適応性に行き着きます。
- **解析に上限を設け、超過時は承認を求める。** 旧来のシェルパーサーでは、サブコマンドが50個を超えると `ask` と判定されます。
- **2件のCVEが明らかにした信頼確立前の時間差。** 以前のリリースでは、ユーザーが信頼ダイアログを承認する*前*に、MCPサーバーと設定内の環境変数が有効になっていました。
- **システム全体にまたがるハーネスの再実装は難しい。** ループ自体は容易に再現できますが、フック、分類器、コンテキスト圧縮、隔離まで含めると難度が上がります。

---

<a id="reading-guide"></a>

## 読み方ガイド

| 読者 | 最初に読む | 次に読む |
|:----------------|:-----------|:----------|
| **エージェント開発者** | [エージェントを自作する](../../docs/build-your-own-agent.md) | [アーキテクチャの詳細](../../docs/architecture.md) |
| **セキュリティ研究者** | [安全性と権限](#safety-and-permissions) | [アーキテクチャの安全対策層](../../docs/architecture.md#seven-independent-safety-layers) |
| **プロダクトマネージャー** | [主なポイント](#key-highlights) | [価値観と設計原則](#values-and-design-principles) |
| **研究者** | [論文全文（arXiv）](https://arxiv.org/abs/2604.14228) | [コミュニティの資料](#community-projects--research) |

`1,884ファイル` ·  `約51万2,000行` ·  `v2.1.88` ·  `7層の安全対策` ·  `5段階のコンテキスト管理` ·  `最大54のツール` ·  `27のフックイベント` ·  `4つの拡張機構` ·  `7つの権限モード`

アーキテクチャの各節では **Claude Code v2.1.88** を扱います。[12月7日の出典ノート](../../docs/agent-design-space-source-notes.md#refresh-2026-12-07)には、最近のリリースでの変更、検証の実践、ハーネスのコストに関する研究をまとめています。

論文のメインPDFリンクは [2026年10月10日付のarXiv v3](https://arxiv.org/abs/2604.14228v3) を開きます。v3では、階層化アーキテクチャ（図3）とコンテキストの図（図6）を描き直し、セッション再開時の挙動と、以前存在した信頼確立前の時間差について明確にしました。[arXiv v2](https://arxiv.org/abs/2604.14228v2) と[2026年4月のリポジトリ内PDF](../../paper/Dive_into_Claude_Code.pdf)はアーカイブとして引き続き参照できます。

---

<details open>
<summary><a id="architecture-at-a-glance"></a><h2>アーキテクチャの概要</h2></summary>

Claude Codeは、実運用向けのコーディングエージェントが必ず直面する **4つの設計上の問い** に、次のように答えています。

| 問い | Claude Codeの答え |
|:---------|:---------------------|
| どこで推論するか？ | モデルが推論し、ハーネスが制約を適用します。コミュニティの推定では、約1.6%が意思決定ロジック、98.4%が基盤です。 |
| 実行エンジンはいくつあるか？ | すべてのインターフェース（CLI、SDK、IDE）が1つの `queryLoop` を使います。 |
| 安全性に関する既定の方針は？ | 拒否を優先し、deny > ask > allow の順で、最も厳しいルールが適用されます。 |
| 実質的なリソース制約は？ | コンテキストウィンドウは旧世代モデルで約200Kトークン、Claude 4.6シリーズで1Mトークンです。コンテキスト管理の各段階は、それぞれの条件で作動します。 |

システムは **5つのアーキテクチャ層** にまたがる **7つのコンポーネント**（ユーザー → インターフェース → エージェントループ → 権限システム → ツール → 状態と永続化 → 実行環境）に分けられます。

<p align="center">
  <img src="../../assets/layered_architecture.png" width="100%" alt="サブシステムを5層に分けた構成図">
</p>

> [!NOTE]
> 安全対策の7層、1ターンあたり9ステップの処理、コンテキスト管理の5段階など、アーキテクチャの詳細は **[docs/architecture.md](../../docs/architecture.md)** を参照してください。

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="values-and-design-principles"></a><h2>価値観と設計原則</h2></summary>

アーキテクチャは、**人間が重視する5つの価値観**から **13の設計原則** を経て実装へとつながっています。

| 価値観 | 中心となる考え方 |
|:------|:----------|
| **人間の決定権** | 権限主体の階層により、人間が制御権を保持します。確認プロンプトの承認率が93%に達して承認疲れが明らかになると、対策として権限の境界を見直しました。 |
| **安全性、セキュリティ、プライバシー** | 人間の注意が途切れたときも、システムが7つの安全機構で保護します。 |
| **信頼できる実行** | 意図された操作を実行します。情報収集・実行・検証を繰り返し、障害時も適切に復旧します。 |
| **能力の増幅** | 「製品ではなく、Unixユーティリティ」。基盤は、モデルが行動するために必要なコンテキストとツールを提供します。 |
| **状況に応じた適応** | CLAUDE.mdの階層、段階的な拡張性、時間とともに変化する信頼関係で対応します。 |

<details>
<summary><b>13の設計原則</b></summary>

| 原則 | 設計上の問い |
|:----------|:----------------|
| 拒否を優先し、必要に応じて人間に判断を委ねる | 未知の操作を許可するか、拒否するか、人間に判断を委ねるか？ |
| 段階的な信頼レベル | 権限レベルを固定するか、ユーザーが時間とともに異なる段階へ進めるようにするか？ |
| 多層防御 | 安全境界を1つ設けるか、複数を重ねるか？ |
| 外部化されたプログラム可能なポリシー | ポリシーをコードに埋め込むか、ライフサイクルフックを備えた外部設定にするか？ |
| コンテキストを希少なリソースとして扱う | 一度の切り詰めで済ませるか、段階的に処理するか？ |
| 追記専用の永続状態 | 可変の状態、スナップショット、追記専用ログのどれを使うか？ |
| 足場を最小限にし、ハーネスを充実させる | エージェントの実装を補助する足場と運用基盤のどちらに投資するか？ |
| ルールよりも価値観を重視する | 固定的な手順に従うか、決定論的な制御のもとで状況に応じて判断するか？ |
| 複数の仕組みを組み合わせられる拡張性 | 単一のAPIを使うか、コストの異なる仕組みを重ねるか？ |
| 可逆性を考慮したリスク評価 | すべてに同じ監督を課すか、元に戻せる操作の監督を軽くするか？ |
| ファイルに基づく透明な設定とメモリ | 内部が見えないDBや埋め込みを使うか、ユーザーが読めるファイルを使うか？ |
| サブエージェント境界の隔離 | コンテキストや権限を共有するか、隔離するか？ |
| 適切な復旧と回復力 | エラーで停止するか、通知せずに復旧するか？ |

</details>

論文では、**AIの支援が開発者の学習にどう影響するか**についても考察しています。[新しいPythonライブラリを学ぶ開発者を対象とするランダム化研究](https://arxiv.org/abs/2601.20245v3)では、AIの支援を受けたグループは、タスク直後の27点満点の小テストで、平均点が4.15点低くなりました。

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="the-agentic-query-loop"></a><h2>エージェントのクエリループ</h2></summary>

<p align="center">
  <img src="../../assets/iteration.png" width="60%" alt="実行時のターンの流れ">
</p>

中核は **ReActパターンのwhileループ** です。コンテキストを組み立て、モデルを呼び出し、ツールを振り分け、権限を確認して実行する流れを繰り返します。実装には、イベントをストリーミングで返す `AsyncGenerator` を使います。

**モデルを呼び出す前に**、コンテキスト管理は Budget Reduction → Snip → Microcompact → Context Collapse → Auto-Compact の5段階を順に検討します。どの段階が実際にコンテキストを変更するかは、機能フラグ、設定、しきい値で決まります。

**1ターンあたり9ステップの処理**は、設定の解決 → 状態の初期化 → コンテキストの組み立て → 条件付きのコンテキスト管理 → モデル呼び出し → ツールの振り分け → 権限の確認 → ツールの実行 → 停止条件の確認、という順序です。

**2つの実行経路**
- `StreamingToolExecutor` はストリーミングでツール呼び出しを受け取った時点で実行を始め、待ち時間を短縮します。
- フォールバックの `runTools` は、ツールを並行実行できるものと排他的に実行するものに分類します。

**復旧処理**には、最大出力トークン数の引き上げ（再試行3回）、問題発生時のコンテキスト圧縮（1ターンに1回）、長すぎるプロンプトの処理、ストリーミングのフォールバック、代替モデルへの切り替えがあります。

**5つの停止条件**は、ツールの呼び出しがない、最大ターン数に達する、コンテキストの上限を超える、フックが介入する、明示的に中断される、のいずれかです。

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="safety-and-permissions"></a><h2>安全性と権限</h2></summary>

<p align="center">
  <img src="../../assets/permission.png" width="75%" alt="権限判定の仕組み">
</p>

**7つの権限モード**は、段階的な信頼レベルを構成します。順に `plan` → `default` → `acceptEdits` → `auto`（機械学習の分類器）→ `dontAsk` → `bypassPermissions` があり、内部用の `bubble` もあります。

**拒否を優先**するルール評価では、適用範囲の広い拒否が範囲の狭い許可に優先します。**7層の安全対策**が、ツールのフィルタリング、権限の判定、フック、サンドボックスをカバーします。v2.1.88では、セッションの権限確認を省略するフラグとコンピューター操作用アプリの許可リストはトランスクリプトに保存されないため、新しいプロセスでセッションを再開するとこれらは引き継がれません。これらの一時的な状態は永続的な権限設定とは別に扱われます。

> [!WARNING]
> **解析の上限:** 旧来のパーサーは、イベントループをブロックしないようにサブコマンド単位の解析に上限を設けています。この経路でサブコマンドが50個を超えると `ask` を返し、コマンドの実行には承認が必要になります。

<details>
<summary><b>詳細（認可処理、autoモードの分類器、CVE）</b></summary>

**認可処理の流れ**は、事前フィルタリング（拒否されたツールを除外）→ PreToolUseフック → 拒否優先のルール評価 → 権限ハンドラー、の順です。ハンドラーはコーディネーター、スウォームワーカー、先行実行する分類器、対話型の4経路に分岐します。

**autoモードの分類器**（`yoloClassifier.ts`）は、内部用と外部用の権限テンプレートを使ってLLMを別途呼び出します。高速フィルターと推論の連鎖の2段階です。

**信頼確立前に処理が実行される時間差**は、修正済みの2件のCVEに共通する根本原因です。以前のリリースでは、ユーザーが信頼ダイアログを承認する*前*の初期化時に、MCPサーバーへの接続と設定内の環境変数が有効になっていました。その結果、拒否優先の認可処理が及ばず、構造上、権限が制限されない時間帯が生じていました。分析対象のv2.1.88のスナップショットでは、標準の対話型起動経路でフックを実行する場合、プロジェクトのMCPサーバーに接続する場合、安全な許可リストに含まれないプロジェクト設定内の環境変数を適用する場合、いずれも事前に信頼の承認が必要です。

</details>

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="extensibility"></a><h2>拡張性</h2></summary>

<p align="center">
  <img src="../../assets/extensibility.png" width="85%" alt="拡張が介入する3つの箇所（組み立て、モデル、実行）">
</p>

**4つの拡張機構**は、フック、スキル、プラグイン、MCPです。コンテキストの消費量は、モデルに渡される指示、定義、結果によって変わります。拡張はループ内の3箇所、**assemble()**（モデルに何が見えるか）、**model()**（どのツールを呼び出せるか）、**execute()**（操作を実行するか、どう実行するか）で作用します。

**ツールプールを組み立てる5ステップ**は、基本ツールの列挙（最大54）→ モードに基づくフィルタリング → 拒否ルールによる事前フィルタリング → MCPの統合 → 重複排除、の順です。

**27のフックイベント**は5カテゴリに分かれ、実行方式はシェル、LLMによる評価、Webhook、サブエージェントによる検証の4種類です。

**プラグインマニフェスト**には、コマンド、エージェント、スキル、フック、MCPサーバー、LSPサーバー、出力スタイル、チャネル、設定、ユーザー設定の10種類のコンポーネントを指定できます。

**スキル**のSKILL.mdには、YAMLフロントマターに15以上のフィールドがあります。SkillToolは現在のコンテキストに情報を追加し、AgentToolは独立したコンテキストを立ち上げます。

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="context-and-memory"></a><h2>コンテキストとメモリ</h2></summary>

<p align="center">
  <img src="../../assets/context.png" width="95%" alt="コンテキストの構築">
</p>

コンテキストウィンドウは、**順序が決まった9つの情報源**から構築されます。CLAUDE.mdの指示は **ユーザーコンテキスト** として取り込まれます。プロンプトの指示はモデルの挙動を導き、権限チェックとサンドボックスはモデルの外側でアクセス制限を適用します。このバージョンのメモリは **ファイルベース** なので、内容を確認、編集、バージョン管理できます。

**CLAUDE.mdの4段階の階層**は、管理者（`/etc/`）→ ユーザー（`~/.claude/`）→ プロジェクト（`CLAUDE.md`、`.claude/rules/`）→ ローカル（`CLAUDE.local.md`、Gitの追跡対象外）です。

**コンテキスト管理の5段階**にはそれぞれ作動条件があります。Budget Reduction → Snip → Microcompact → Context Collapse（読み込み時に元データを変更せずに表示を構成）→ Auto-Compact（モデルによる要約）の順です。

**メモリの検索**にはLLMを使い、メモリファイルのヘッダーを調べ、関連するファイルを最大5件選びます。埋め込みとベクトル類似度は使いません。

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="subagent-delegation"></a><h2>サブエージェントへの委任</h2></summary>

<p align="center">
  <img src="../../assets/subagent.png" width="90%" alt="サブエージェントのアーキテクチャ">
</p>

**6つの組み込みタイプ**（Explore、Plan、General-purpose、Guide、Verification、Statusline）に加え、`.claude/agents/*.md` からカスタムエージェントを定義できます。サイドチェーンのトランスクリプトで各ワーカーの履歴を分離し、返す内容を簡潔にすれば、親のコンテキストへの流入を抑えられます。ワークツリー、リモート、プロセス内では実行形態が異なり、ファイルアクセスと権限はコンテキストの分離とは別に決まります。調整にはPOSIXの `flock()` を使います。

**SkillToolとAgentTool**の違いは、SkillToolが現在のコンテキストに指針を追加し、AgentToolが別のコンテキストへ作業を委任する点です。トークン消費量は、実施する作業と返される結果によって異なります。

**権限モードの上書き**では、親が `bypassPermissions`、`acceptEdits`、`auto` のいずれかに設定されている場合を除き、サブエージェントの `permissionMode` が適用されます。明示的なユーザーの判断は常に最優先です。

**カスタムエージェント**のYAMLフロントマターには、tools、disallowedTools、model、effort、permissionMode、mcpServers、hooks、maxTurns、skills、メモリのスコープ、バックグラウンドフラグ、隔離モードを指定できます。

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="session-persistence"></a><h2>セッションの永続化</h2></summary>

<p align="center">
  <img src="../../assets/session_compact.png" width="75%" alt="セッションの永続化とコンテキスト圧縮">
</p>

セッション履歴は、追記専用のJSONLトランスクリプト、全体のプロンプト履歴、サブエージェントのサイドチェーンの3経路で保持されます。v2.1.88では、セッションの権限確認を省略するフラグとコンピューター操作用アプリの許可リストはトランスクリプトに保存されません。`--resume` で新しいプロセスを開始した場合は引き継がれず、実行中のセッション内で再開または分岐した場合は、付与済みの権限が保持されます。永続的なポリシー、セッションモード、一時的な権限付与では、有効期間が異なります。

**メッセージチェーンの補正:** 圧縮の境界に `headUuid`、`anchorUuid`、`tailUuid` を記録します。セッションローダーは読み込み時にメッセージチェーンを補正し、ディスク上のデータを破壊的に編集しません。

**チェックポイント:** `--rewind-files` 用のファイル履歴のチェックポイントを `~/.claude/file-history/<sessionId>/` に保存します。

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="new-signals-in-the-agent-design-space"></a><h2>エージェント設計の新たな動き</h2></summary>

Claude Codeは具体的な出発点を示します。モデルが行動を選び、その周囲のシステムがツール、コンテキスト、権限、復旧を管理します。最近の取り組みでは、その選択を長時間のタスク全体につなげるため、作業をどう組み立てるか、中断後に何を引き継ぐか、どの経験を再利用するか、次に進むためにどのような証拠が必要かを扱っています。

| 設計への示唆 | エージェント開発者にとっての意味 | 代表例 |
|:---|:---|:---|
| **Graph Engineeringで関係を明示する** | タスクの依存関係、エージェントの責任範囲、実行時の状態を別々に表現します。グラフのノード内では、エージェントが自ら行動を選べます。 | [Graph Engineeringのサーベイ](https://arxiv.org/abs/2608.21156)、[Agent Graph](https://github.com/context4ai/agent-graph/tree/387f80db65bf20a61bc666b4fa885200fcedad08) |
| **長時間のタスクには明示的な実行時状態が必要** | 目標、セッション、ワーカー、チェックポイント、結果の引き渡しを明示的に追跡します。復旧時には、未完了の操作ごとに誰が引き継ぐかを明確にします。 | [Cursorのクラウドエージェント](https://cursor.com/blog/cloud-agent-lessons)、[Google Managed Agents](https://blog.google/innovation-and-ai/technology/developers-tools/managed-agents-gemini-api/)、[Microsoft Agent 365](https://www.microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations/)、[Databricks Omnigent](https://www.databricks.com/blog/introducing-omnigent-meta-harness-combine-control-and-share-your-agents) |
| **コンテキストとメモリにはライフサイクルのルールが必要** | 作業用コンテキストと再利用可能なメモリを、それぞれの有効期間に応じて管理します。記憶した経験について出典、適用範囲、更新ルール、検索コストを確認できるようにします。 | [LangChain Context Hub](https://www.langchain.com/blog/introducing-context-hub)、[AWS AgentCore](https://aws.amazon.com/blogs/machine-learning/break-the-context-window-barrier-with-amazon-bedrock-agentcore/)、[Anthropicのマネージドエージェントのメモリ](https://platform.claude.com/docs/en/managed-agents/memory) |
| **アクセスを制限するには実行境界が必要** | 権限、ネットワークの到達範囲、ファイルシステムへのアクセス、認証情報の管理、テナントの隔離、サンドボックスをアーキテクチャに組み込みます。 | [CodexのWindowsサンドボックス](https://openai.com/index/building-codex-windows-sandbox/)、[Codexを安全に実行する](https://openai.com/index/running-codex-safely/)、[Anthropicのセルフホスト型サンドボックス](https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes) |
| **ツールやスキルにもサプライチェーンがある** | ツール、スキル、プラグインの提供元とバージョンを管理し、インストールポリシー、更新ポリシー、サーバーの識別、操作の承認を個別に定義します。 | [NSAのMCPセキュリティガイド](https://www.nsa.gov/Portals/75/documents/Cybersecurity/CSI_MCP_SECURITY.pdf)、[GitHubのMCP許可リスト](https://github.blog/changelog/2026-04-16-copilot-cli-supports-custom-registry-based-mcp-allowlists/)、[A2Aの節目](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year) |
| **人間が実行全体を制御できるようにする** | 目標設定、計画、承認、中断、レビューできる差分、判断の引き上げをサポートし、複数のエージェントが書き込めるときは担当を明確にします。 | [どこからでもCodexを操作](https://openai.com/index/work-with-codex-from-anywhere/)、[Copilotのクラウドエージェント](https://github.blog/changelog/2026-04-01-research-plan-and-code-with-copilot-cloud-agent)、[Cognitionのマルチエージェント](https://cognition.ai/blog/multi-agents-working) |
| **実行を制御する判断にも専用の評価が必要** | ワーカーが各ステップを実行できるかに加え、エージェントがどの時点で続行、検証、支援要請、停止を選ぶべきかを評価します。 | [LoopArena](https://arxiv.org/abs/2608.28281) |
| **可観測性を改善につなげる** | トレースを基に、失敗原因を検証可能な仮説にします。関連するタスクで変更案を試し、回帰テストで既存の成功例を守り、新規ケースで改善を確認します。 | [LangSmith Engine](https://www.langchain.com/blog/how-we-built-langsmith-engine-our-agent-for-improving-agents)、[OpenAIのエージェント改善ループ](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)、[AWS AgentCore Evaluations](https://aws.amazon.com/blogs/machine-learning/build-reliable-ai-agents-with-amazon-bedrock-agentcore-evaluations/) |

[Graph Engineeringのサーベイ](https://arxiv.org/abs/2608.21156)では、タスクグラフ、エージェントグラフ、実行時状態グラフを軸に議論を整理しています。著者が提案するこの枠組みは、先行するグラフベースのシステムを踏まえたもので、設計ガイドで扱う推論、委任、永続化の判断につながります。

[Codexのローカルメモリ](https://learn.chatgpt.com/docs/customization/memories)を有効にすると、選ばれた経験がセッション間で引き継がれます。作業用コンテキストの管理は別の設計事項です。[v0.153.4では要約による圧縮を維持](https://github.com/openai/codex/blob/3d2ee51ca2d5db578f328aa75e20aa22c0197c9a/codex-rs/core/src/compact.rs)する一方、[実験的なコンテキスト管理モード](https://learn.chatgpt.com/docs/config-file/config-reference)では、ノート、検索可能な履歴、新しいコンテキストウィンドウを使います。このモードが変えるのは、長時間のタスクを複数のウィンドウにまたがって続ける方法です。バックグラウンドでセッションをまたいで経験を抽出する仕組みは別にあります。

この実験的なスイッチは [Codex CLI 0.153.0でリリース](https://github.com/openai/codex/releases/tag/rust-v0.153.0)され、既定では無効で、アカウントとバックエンドに制約があります。9月6日のソース変更でモデルの対応有無の確認が追加され、同梱のGPT-6-Astraが対応モデルに指定されました。[出典ノート](../../docs/agent-design-space-source-notes.md#source-codex-context-management)では、この後のソースリビジョンとv0.153.4を区別しています。変更の対象はコンテキスト管理プロトコルとモデル連携で、公開情報からは、モデル内部に新しい形式の永続メモリがあるところまでは確認できません。

グラフは完了した実行のレビューにも使えます。エージェント間の通信にはメッセージ配信のルールが、メモリには想起と訂正のルールが必要です。モデル、プロンプト、スキルの変更には、明示的な受け入れテストが必要です。[9月15日の出典ノート](../../docs/agent-design-space-source-notes.md#refresh-2026-09-15)に、出典、日付、バージョンを記載しています。

最近のリリースや研究にも例があります。Claude Codeでプラグインmodが初めて掲載されたのはv2.1.287です。modはClaude Codeのプロセス内で動作し、組織ポリシーが定める範囲でツール呼び出しを承認できます。VS Code拡張では、現在のターンを停止してもバックグラウンドのエージェントが動き続けることがあります。再試行やロールバックには、同じ操作の二重実行を防ぐルールと、リモートシステム上の変更も含めて副作用を取り消す手段が必要です。計測されたハーネス間の差の中には、同じ構成で実行を繰り返したときのばらつきの範囲内に収まるものがあります。また、評価に使うLLMを固定しても、評価対象のエージェントのバージョンによって誤り方が変わる場合があります。[10月6日の出典ノート](../../docs/agent-design-space-source-notes.md#refresh-2026-10-06)に、出典、日付、バージョンを記載しています。

[設計ガイド](../../docs/build-your-own-agent.md)では、こうした選択肢を掘り下げています。[出典ノート](../../docs/agent-design-space-source-notes.md#september-2026)には、確認したバージョン、公開日、証拠から言える範囲を記録しています。

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="build-your-own-ai-agent-a-design-guide"></a><h2>AIエージェントを自作するための設計ガイド</h2></summary>

> Claude Codeのアーキテクチャと、ここで取り上げるさまざまなシステムを基に、エージェントの設計で下すべき判断を整理したガイドです。

実運用向けのエージェントでは、次の判断が必要になります。

| 設計項目 | 問い | 要点 |
|:---------|:-------------|:------------|
| [**推論を担う場所**](../../docs/build-your-own-agent.md#decision-1-where-does-reasoning-live) | モデルとハーネスは、どこまでロジックを分担するか？ | どの依存関係や確認をコードに持たせ、どの判断をモデルに委ねるかを決めます。 |
| [**安全性の方針**](../../docs/build-your-own-agent.md#decision-2-what-is-your-safety-posture) | 有害な操作をどう防ぐか？ | 各制御の適用範囲と、チェックだけでは判定できない場合の挙動を決めます。 |
| [**コンテキスト管理**](../../docs/build-your-own-agent.md#decision-3-how-do-you-manage-context) | モデルに何が見えるか？ | 現在の会話に使える予算と、経験を再利用するためのライフサイクルを分けて考えます。 |
| [**拡張性**](../../docs/build-your-own-agent.md#decision-4-how-do-you-handle-extensibility) | 拡張をどう組み込むか？ | 検出、インストール、更新、実行権限を個別に決めます。 |
| [**サブエージェントの構成**](../../docs/build-your-own-agent.md#decision-5-how-do-subagents-work) | コンテキストを共有するか、隔離するか？ | 担当、コンテキストの境界、各ワーカーが返す証拠を定義します。 |
| [**セッションの永続化**](../../docs/build-your-own-agent.md#decision-6-how-do-sessions-persist) | 何を引き継ぐか？ | 現行のポリシーに従ってタスクの状態を復元し、一時的な権限付与の有効期間を明示します。 |

**ガイド全文は [docs/build-your-own-agent.md](../../docs/build-your-own-agent.md) で読めます。**

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent"></a><h2>Claude Code、OpenClaw、Hermes-Agentの比較</h2></summary>

次の表は、論文第10節の6つの設計上の問いに沿って、Claude Code v2.1.88、[OpenClaw](https://github.com/openclaw/openclaw) の `462d8e3bc0`、[Hermes Agent](https://github.com/NousResearch/hermes-agent) の `f1f42a7b9f` の3つのスナップショットを比較します。OpenClawは複数のチャネルに対応する個人アシスタントのゲートウェイです。Hermes Agentは複数のデプロイ環境に対応します。ソースのバージョンは[手法の付録](https://arxiv.org/html/2604.14228v3#A1.SS1)を参照してください。

| 設計項目 | Claude Code（v2.1.88）[![スター](https://img.shields.io/github/stars/anthropics/claude-code.svg?style=social&label=Star)](https://github.com/anthropics/claude-code) | OpenClaw [![スター](https://img.shields.io/github/stars/openclaw/openclaw.svg?style=social&label=Star)](https://github.com/openclaw/openclaw) | Hermes-Agent [![スター](https://img.shields.io/github/stars/NousResearch/hermes-agent.svg?style=social&label=Star)](https://github.com/NousResearch/hermes-agent) |
|:---|:---|:---|:---|
| **システムの対象とデプロイ** | ユーザー単位でコードを書くためのCLI、SDK、IDEインターフェース。どの入口でも1つの非同期ジェネレーター `queryLoop` を使用。 | ローカル優先のWebSocketゲートウェイ。既定のポートは18789で、既定ではループバックにバインドし、別のバインド先も選択可能。約23のメッセージングチャネルを内蔵エージェントランタイムに振り分ける。macOS、iOS、Androidの連携アプリあり。 | 入口は `hermes`（対話型CLI）、`hermes-agent`（プログラムから使うランタイム）、`hermes-acp`（ACPサーバー）の3つ。ゲートウェイアダプターは、セッション単位のAIAgentインスタンスにメッセージを振り分ける。インスタンスはLRU方式でキャッシュされる（最大128、非稼働時のTTLは1時間）。`hermes mcp serve` でMCPサーバーとしても動作。 |
| **信頼モデルとセキュリティ** | 拒否優先で操作ごとに評価。7つの権限モードと、LLMベースのautoモード分類器（`yoloClassifier` / `sideQuery`）を使用。セッション単位の権限状態（セッションの権限確認を省略するフラグ、アプリの許可リストの状態）はトランスクリプトに保存されず、新しいプロセスで再開したセッションには引き継がれない。 | ゲートウェイごとに信頼された操作者は1人。DMのペアリングコード、送信者の許可リスト、ゲートウェイ認証を使う。エージェントごとにツールの許可・拒否を設定。Docker、SSH、OpenShellによるサンドボックスはオプトインで、既定では無効。`non-main` モードは非メインセッションのみサンドボックス化。悪意のあるテナントを想定したマルチテナント隔離は、明示的にサポート対象外。 | 危険なコマンドをパターンで検出し、承認状態をセッション単位で保持。CLIでは対話型、ゲートウェイでは非同期のプロンプトを使う。補助LLMによるスマート承認が低リスクのコマンドを自動承認し、永続的な許可リストは `config.yaml` に保存される。サブエージェントのワーカースレッドでは、既定で危険なコマンドを自動拒否する（バッチ・cron実行向けのオプトイン設定は `subagent_auto_approve`）。 |
| **エージェントのランタイムとツール** | 非同期ジェネレーター `queryLoop` が1つあり、イベントをストリーミングで返す。環境と機能フラグでツールレジストリを制御。API呼び出し前の圧縮（Snip、Microcompact、Context Collapse、Auto-Compact）は条件付きで実行され、Auto-Compactはまずセッションメモリの圧縮を試みる。 | ゲートウェイのRPCディスパッチ層にエージェントランタイムを内蔵。`agent` RPCはパラメーターを検証してすぐ受け付け、非同期に実行し、ゲートウェイプロトコルでライフサイクルイベントとストリームイベントを返す。セッションごとのキューで直列化し、任意で全体共通のレーンを使える。 | whileループに、ターンごとの明示的な反復上限と猶予の呼び出し枠を備える。ターンごとにチェックポイントを重複排除。ゲートウェイの `step_callback` フックは反復のたびに発火。補助モデルによるコンテキスト圧縮では、冒頭と末尾を保持し、中間のターンを要約する。 |
| **拡張アーキテクチャ** | フック、スキル、プラグイン、MCPの4つの拡張機構。コンテキストの消費量はモデルに渡る内容次第。27のフックイベントと10種類のプラグインコンポーネント。 | マニフェスト中心のプラグインシステムで、12の機能カテゴリが文書化されている。中央レジストリがツール、チャネル、プロバイダー設定、フック、HTTPルート、CLIコマンド、サービスを公開。スキルは別の層で、複数の取得元（ワークスペースが最優先）と公開レジストリClawHubを利用。`openclaw mcp` はMCPサーバーインターフェースと、外部MCPサーバーに接続するクライアントレジストリを提供。 | `plugins/` に12のプラグインを同梱（context_engine、disk-cleanup、example-dashboard、google_meet、hermes-achievements、image_gen、kanban、memory、observability、platforms、spotify、strike-freedom-cockpit）。MCPサーバー（`mcp_serve.py`）は10のツールを公開し、ACPアダプター（`acp_adapter/`）はHermesをACPサーバーとして公開。 |
| **メモリとコンテキスト** | CLAUDE.mdは4段階の階層。API呼び出し前の圧縮（Snip、Microcompact、Context Collapse、Auto-Compact）を実施。LLMがMarkdown形式のメモリファイルから選択する。 | ワークスペースの初期化ファイル（AGENTS.md、SOUL.md、TOOLS.md、IDENTITY.md、USER.md）に加え、条件に応じてBOOTSTRAP.md、HEARTBEAT.md、MEMORY.mdを読み込む。メモリは別のシステム（MEMORY.md、`memory/YYYY-MM-DD.md` の日次ノート、任意のDREAMS.md）。埋め込みプロバイダーを設定すると、ベクトル検索とキーワード検索を組み合わせる。実験的なdreamingは情報を長期メモリに移すための仕組み。圧縮プロバイダーは差し替え可能。 | 状態をSQLiteに保存し、FTS5の全文検索とWALモードの並行読み取りに対応。圧縮で分割されたセッションを `parent_session_id` のチェーンでつなぐ。`plugins/memory/` で交換可能な8つのメモリバックエンド（byterover、hindsight、holographic、honcho、mem0、openviking、retaindb、supermemory）を提供。補助LLMによる圧縮は独立したコンテキスト管理層。 |
| **マルチエージェントの構成** | サイドチェーンのトランスクリプトを使ってサブエージェントに委任。組み込みエージェント定義は6つ（利用可否はビルドやモードによる）で、カスタム定義も可能。親には1つの要約メッセージが返る（プロセス内やトランスクリプトを閲覧できる場合は、内部の詳細がより多く残る）。隔離設定には `worktree` と `remote` があり、スウォームの経路では `in-process` のチームメイト用バックエンドを使う。 | 2層構成。（1）マルチエージェントルーティング。チャネルごとに隔離されたエージェントが、専用のワークスペース、認証プロファイル、セッションストア、モデル設定を持ち、決定論的なバインディングルールで振り分けられる。（2）サブエージェントへの委任。`maxSpawnDepth` は1～5で、既定値は1、推奨値は2。ツールのポリシーは深さに応じて変わる。プロジェクトの方針（VISION.md）は、エージェント階層のフレームワークを既定で採用しない。 | `delegate_task` ツールが `ThreadPoolExecutor` 内で子AIAgentインスタンスを起動する（親は子の完了まで待機）。子は新しい会話履歴、専用の `task_id`、制限されたツールセットを持つ（`DELEGATE_BLOCKED_TOOLS` が `delegate_task`、`clarify`、`memory`、`send_message`、`execute_code` を除外）。深さの既定値は `MAX_DEPTH = 1`（上限3まで設定可能）。既定で子を3つまで並行実行。 |

**比較から分かることは3つあります。** 第一に、**デプロイ先の環境**が他の設計を方向づけます。ユーザー単位のコーディングCLIでは操作ごとの承認と単一の実行ループに、複数チャネルのゲートウェイでは境界での信頼とチャネル単位のエージェントに、さまざまな環境に展開するメッセージング・クラウド向けエージェントではオプトインのコンテナ・クラウド隔離、LLMによるスマート承認、交換可能なメモリバックエンドに行き着きます。第二に、**拡張層には各システムの違いが最もはっきり表れます。** Claude Codeには4つの異なる拡張機構があり、OpenClawではゲートウェイのレジストリが拡張機能を管理し、Hermes-Agentにはプラグインと、他のエージェントが接続できるMCPおよびACPのサーバーインターフェースが同梱されます。第三に、**メモリには幅広い構成があります。** 閲覧可能なMarkdownファイル（Claude Code）、ファイルに加えて任意のベクトル検索と実験的なdreaming（OpenClaw）、全文索引（FTS5）と、専用のベクトル検索やRAGのプロバイダーを含む8つの交換可能なバックエンド（Hermes-Agent）です。この表では、同じ設計空間で各システムがたどり着いた3つの異なる構成を見比べられます。

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<a id="find-resources-by-design-question"></a>

## 設計上の問いから資料を探す

ここまでの各節では、設計上の問いに対するClaude Codeの答えを示しました。以下の資料一覧は種類ごとに整理されており、この表からは、関心のある問いを起点に資料を探せます。

| 設計上の問い | Claude Codeの答え | 外部資料の場所 |
|:---|:---|:---|
| **1ターンは実際にどう動くか？** エージェントループ、ツールの振り分け、復旧。 | [エージェントのクエリループ](#the-agentic-query-loop) | [アーキテクチャ分析](#architecture-analysis) · [オープンソースの再実装](#open-source-reimplementations) · [コーディングエージェントのCLI](#coding-agent-clis-and-ide-harnesses) · [ハーネスエンジニアリング](#general-harness-engineering-design-space-resources) |
| **誰が何を許可されるか？** 権限、承認、サンドボックス。 | [安全性と権限](#safety-and-permissions) | [セキュリティ研究と事例](#security-research--incidents) · [ランタイムとサンドボックス基盤](#runtime--sandbox-infrastructure) · [製品ドキュメント](#product-documentation) · [関連論文](#related-academic-papers) |
| **どう拡張するか？** フック、スキル、プラグイン、MCP。 | [拡張性](#extensibility) | [スキルとハーネスの拡張](#skills-and-harness-extensions) · [MCPエコシステム](#mcp-ecosystem) · [製品ドキュメント](#product-documentation) |
| **モデルには何が見えるか？** コンテキストの組み立て、メモリ、圧縮。 | [コンテキストとメモリ](#context-and-memory) | [メモリと永続コンテキスト](#memory-and-persistent-context) · [ブログと技術記事](#blog-posts--technical-articles) · [関連論文](#related-academic-papers) |
| **作業をどう分担するか？** サブエージェント、チーム、オーケストレーション。 | [サブエージェントへの委任](#subagent-delegation) | [エージェントフレームワークとオーケストレーション](#agent-frameworks-and-orchestration) · [ベンダー横断のエンジニアリング](#cross-vendor-code-agent-engineering) · [システム間の比較](#cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent) |
| **再起動後に何が残るか？** セッション、チェックポイント、永続化。 | [セッションの永続化](#session-persistence) | [ランタイムとサンドボックス基盤](#runtime--sandbox-infrastructure) · [ベンダー横断のエンジニアリング](#cross-vendor-code-agent-engineering) |
| **うまくいったとどう判断するか？** 評価、ベンチマーク、トレース分析。 | [新たな動き：観測から改善へ](#new-signals-in-the-agent-design-space) | [評価とベンチマーク](#evaluation--benchmarks) · [関連論文](#related-academic-papers) |

設計上の問いを横断する動向は、[エージェント設計の新たな動き](#new-signals-in-the-agent-design-space)を参照してください。

---

<details>
<summary><a id="community-projects--research"></a><h2>コミュニティのプロジェクトと研究</h2></summary>

Claude Codeのアーキテクチャに関わるリポジトリ、再実装、関連論文をまとめました。

<a id="official-anthropic-resources"></a>

### Anthropic公式資料

論文全体で参照している一次資料です。Anthropicのエンジニアリングと研究の記事、および製品ドキュメントを収録しています。

<a id="research--engineering-blogs"></a>

#### 研究・エンジニアリングブログ

| 記事 | トピック |
|:--------|:------|
| [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) | 基礎となる記事。大規模なフレームワークより、組み合わせ可能な単純なパターンを重視。 |
| [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | コンテキストの取捨選択とトークン予算の管理。 |
| [The New Rules of Context Engineering for Claude 5 Generation Models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) | Anthropicは新しいモデル向けにClaude Codeのシステムプロンプトを80%以上削減し、同社のコーディング評価では測定可能な性能低下がありませんでした。一律のルールはモデルの判断に、ツール利用の例は分かりやすいインターフェースに、コンテキストの先読みはスキルやツール定義のオンデマンド読み込みに切り替えることを勧めています。モデルの変化に合わせて、ハーネスの指示を定期的に見直し、削ることも必要だという考え方です。 |
| [Reducing cost and improving performance with Claude Platform](https://claude.com/blog/reducing-cost-and-improving-performance-with-claude-platform), [Automating eval design and hillclimbing with Claude](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) | 9月8日、AnthropicはClaude APIスキルのprompt-audit、hillclimb、cost-optimizeワークフローを紹介しました。hillclimbは、評価が与えられると訓練ケースで変更の方向を決め、取り分けておいたテストセットで最終構成を評価します。9月28日の続報では、コードベース内に評価を構築し、採点の一貫性や基盤での障害を確認する `build-eval` が追加されました。hillclimbの実行前には、評価のノイズが、対応に値する最小の改善幅を下回ることを確認します。最終的な改善がノイズの範囲内なら、マージを見送るよう勧めます。例はAnthropic自身によるもので、独立した追試は行われていません。 |
| [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) | 12月7日：Anthropicのフォワードデプロイドエンジニアは、本番システムのスナップショットから評価を構築し、モックのMCPサーバー経由で提供します。評価の各バージョンを固定し、ホールドアウトセットを確保し、失敗をクラスタリングしてから修正し、リリース前にはエージェントをシャドーモードで動かします。 |
| [A Harness for Every Task: Dynamic Workflows in Claude Code](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code) | サブエージェントをプログラムで調整する設計についてAnthropicが説明しています。分類して実行、分散して統合、対抗的な検証、生成して絞り込み、トーナメント、完了まで反復という6つの再利用可能なパターンを挙げ、調整の状態を単一モデルのコンテキストから、多数の隔離されたエージェントを実行・再実行できるスクリプトに移します。 |
| [Prompt Caching with Claude](https://www.anthropic.com/news/prompt-caching) | キャッシュの読み取りは通常の10%、書き込みは125%のコスト。既定のTTLは5分。このプラットフォーム機能があるため、Claude Codeがキャッシュを考慮してコンテキストを圧縮することに設計上の意味があります。 |
| [Harness Design for Long-Running Application Development](https://anthropic.com/engineering/harness-design-long-running-apps) | 自律的なフルスタック開発向けのハーネスアーキテクチャと、マルチエージェントのパターン。 |
| [Claude Code Auto Mode: A Safer Way to Skip Permissions](https://www.anthropic.com/engineering/claude-code-auto-mode) | 機械学習の分類器による承認の自動化。承認率93%という数値の出典。 |
| [Auto Mode Is Now the Default in Claude Code](https://claude.com/blog/auto-mode-default-in-claude-code) | 2026年8月7日に発表され、8月14日に展開が完了。Pro、Max、Teamではautoモードが既定になり、EnterpriseとAPI経由（Claude API、Bedrock、Vertex、Foundry）ではオプトインのままです。根拠となった1,053人のテスターによる調査では、混入させた危険なコマンドの検出率は手動レビューが13.6%、分類器が89%でした。有害な操作が起きたセッションの割合は、手動承認時の6.3%から2.4%に低下しました。上記のautoモードの記事で紹介された機能が、オプションから既定に変わった節目です。 |
| [Beyond Permission Prompts: Making Claude Code More Secure and Autonomous](https://www.anthropic.com/engineering/claude-code-sandboxing) | サンドボックスを使ったセキュリティ対策で、権限確認のプロンプトが84%減少。 |
| [How We Contain Claude Across Products](https://www.anthropic.com/engineering/how-we-contain-claude) | claude.ai、Claude Code、Coworkにおける封じ込め（2026年5月）。人間が確認に関与するClaude Codeのサンドボックス、承認疲れ、被害範囲の抑制を取り上げます。 |
| [Containing AI agents with honeytokens](https://www.anthropic.com/research/honeytokens) | 12月3日：ハニートークンは、エージェントが見るべきでない場所に置くおとりの文字列です。推論フックが各プロンプトを検査し、コンテキストにおとりが現れた時点で応答を止めます。参照実装のツールはエラーにそのトークンを含めて返すため、親エージェントも停止します。記録済みのサンドボックス脱出をリプレイした結果、Anthropicは、トークンがその約93%を阻止でき、脱出のなかったセッションでは誤検知もなかったと推定しています。 |
| [Measuring AI Agent Autonomy in Practice](https://anthropic.com/research/measuring-agent-autonomy) | 長期的な利用の観測。経験を積むと自動承認率が約20%から40%超に上昇。 |
| [Agentic Coding and Persistent Returns to Expertise](https://www.anthropic.com/research/claude-code-expertise) | 実際の分担を初めて定量化したAnthropicの報告。計画上の判断の約70%を人間が下す一方、実行上の判断では約20%です。1つのプロンプトにつきClaudeの操作が平均約10回発生し、人間が次に介入するまで100回を超えることもあります。人間が介入できる箇所と監督コストに関する論文の主張を裏づける観測です。 |
| [Our Framework for Developing Safe and Trustworthy Agents](https://www.anthropic.com/news/our-framework-for-developing-safe-and-trustworthy-agents) | 責任あるエージェントのデプロイに向けたガバナンスの枠組み。 |
| [When AI Builds Itself](https://www.anthropic.com/institute/recursive-self-improvement) | Anthropic Instituteが再帰的自己改善を論じます。AIによるAI開発の加速、研究の方向づけや見通しを立てる力に残る差、ガバナンスのシナリオを扱います。 |
| [Scaling Managed Agents: Decoupling the Brain from the Hands](https://www.anthropic.com/engineering/managed-agents) | 推論、実行、セッションを分離するホスト型サービスのアーキテクチャ。 |
| [An Update on Recent Claude Code Quality Reports](https://www.anthropic.com/engineering/april-23-postmortem) | 品質低下と受け取られた事象の事後分析。推論の労力の既定値、キャッシュ最適化の不具合、システムプロンプトの変更という3件を扱います。 |
| [Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8) | 2026年5月のモデル更新。判断力と率直さが向上し、指摘されないコードの欠陥が約4分の1になり、自律実行が長く続くようになりました。動的ワークフローを研究プレビューとして導入しました。 |
| [Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5) | Anthropicは2026年6月、同一の基盤モデルにこの2つの名称を付けて発表しました。Fable 5は一般向けに公開され、一部のリクエストをOpus 4.8へ振り分ける安全策を備えていました。Mythos 5の利用は限られたグループに限定されました。Anthropicは、自社のソフトウェアエンジニアリングおよびエージェント型コーディングのベンチマークで高い成績を報告しています。 |
| [Statement on Suspending Access to Fable 5 and Mythos 5](https://www.anthropic.com/news/fable-mythos-access) | Fable 5とMythos 5へのアクセス停止に関するAnthropicの声明。米国の輸出管理指令（2026年6月12日）が外国籍のユーザーによるアクセスを制限し、Anthropicは公開から数日後に世界中の全ユーザーに対し両モデルを無効化しました。[再提供の発表](https://www.anthropic.com/news/redeploying-fable-5)によると、7月1日にFable 5は世界全体でアクセスが再開し、Mythos 5は米国の一部の組織向けに再開しました。 |

<a id="product-documentation"></a>

#### 製品ドキュメント

| ドキュメント | トピック |
|:---------|:------|
| [Claude Code v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336), [v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) | autoモードが操作をチェックできない場合、VS Code、デスクトップアプリ、バックグラウンドのエージェントは、そうした操作の大半を拒否せず、ユーザーに確認するようになりました。一方、`claude -p` とSDKの実行は `is_error: true` と終了コード1で終了します。Claude Desktop自体のMCPサーバーについては、フックに `built_in` フラグが渡されます。再起動後、バックグラウンドのセッションは、停止またはキャンセルされたターンを再実行しなくなりました。 |
| [Claude Code v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333), [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) | ローカルの `/code-review` は、既定ブランチのルートにある `REVIEW.md` を読みます。`/claude-api harness-audit` は旧世代のモデル向けに調整されたハーネスのコードを探し、変更案を差分で示します。`Interrupt` フックはターンの中断元を通知します。 |
| [Claude Projects（ベータ版）](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise) | コーディネーターが作業を複数のスレッドに分け、各スレッドはプロジェクトの指示を引き継いで並行に進みます。クラウドのスレッドはプロジェクトのメモリを参照でき、ノートPCを閉じた後も動き続けます。新規プロジェクトはメンバーごとに作成されます。対象のTeam組織では12月9日から順次、既定で有効になります。Enterpriseでは組織のオーナーが有効にできます。 |
| [Code Mode](https://code.claude.com/docs/en/code-mode) | Claude Code v2.1.323で導入されたオプトインの試験機能。JavaScriptスクリプトでツール呼び出しをまとめ、選んだ出力だけを返せます。ツールの権限とフックは引き続き適用されます。 |
| [Skills over MCP](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) | 対応するサーバーはツールとともにスキルを提供します。クライアントは必要に応じてスキルを読み込み、サーバー側で更新できます。スキルはパブリックベータで、発表ではファイルのアップロードが今後予定されています。 |
| [Claude Ship](https://claude.com/resources/articles/introducing-claude-ship) | GitHubのPRのレビュー、修正、ポリシーに基づく承認を分けます。PR StewardとClaude Approvalsはベータ版です。既存のブランチ保護と必須チェックは引き続き適用されます。 |
| [How Claude Code Works](https://code.claude.com/docs/en/how-claude-code-works) | エージェントループ、ツール、端末の自動化についての公式概要。 |
| [Permissions](https://code.claude.com/docs/en/permissions) | 段階的な権限システム、モード、きめ細かなルール。 |
| [Hooks](https://code.claude.com/docs/en/hooks) | 27のフックイベントのリファレンス、実行モデル、ライフサイクルイベント。 |
| [Mods](https://code.claude.com/docs/en/plugins/mods/overview), [Manage mods for your organization](https://code.claude.com/docs/en/plugins/mods/admin) | v2.1.287（2026年10月1日）で初掲載。modはプラグインに同梱されるJavaScriptまたはTypeScriptの関数です。Claude Codeのプロセス内でサンドボックスを介さずに動作し、ツール呼び出し、プロンプト、権限チェック、インターフェースイベントの監視、書き換え、応答ができます。modは権限プロンプトが表示される前にツール呼び出しを承認できますが、プロンプトの表示内容は変更できません。管理対象の設定、またはTeamやEnterpriseのログインが適用される場合は、組み込みのガードが先に読み込まれます。管理者が `allowModsToOverrideDenyRules` を設定した場合を除いて拒否ルールがユーザーのmodより優先され、管理対象の `PreToolUse` フックも優先されます。また、管理対象の設定を読み込めない場合は、ガードがユーザーのmodを拒否します。ユーザーのmodは `ask` ルールで確認が必要な呼び出しを承認でき、autoモードではその呼び出しに分類器が使われません。拒否ルールはmod自身のファイル操作やプロセス呼び出しには適用されません。信頼されていないディレクトリでの対話型セッションでは、信頼プロンプトに回答するまでmodは読み込まれません。 |
| [Memory](https://code.claude.com/docs/en/memory) | CLAUDE.mdの階層、自動メモリ、学習した設定や好み。 |
| [Programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) | 最初のベータ版は2025年11月公開。現行のドキュメントは、クライアントのツール結果を待つ間はPythonコードが一時停止し、同じコンテナ内で再開すると説明しています。クライアントは結果とともにコンテナIDを返します。モデルにはプログラムの最終出力が渡るため、ツールの生データはあらかじめプログラムで処理できます。 |
| [Sub-agents](https://code.claude.com/docs/en/sub-agents) | 特定の役割を持つ隔離されたアシスタント、カスタムプロンプト、ツールアクセス。 |
| [Orchestrate Subagents at Scale with Dynamic Workflows](https://code.claude.com/docs/en/workflows) | ClaudeがJavaScriptで調整用スクリプトを書き、バックグラウンドのランタイムが同時に最大16、合計最大1,000のサブエージェントに処理を分配します。中間状態はコンテキストウィンドウの外にあるスクリプト変数に保持されます（v2.1.154以降）。開始時のプロンプトはユーザーの権限モードに従います。ワークフローが起動するサブエージェントは常に `acceptEdits` で動作し、ユーザーのモードにかかわらずセッションのツール許可リストを継承するため、実行中のファイル編集は自動承認されます。 |
| [Configure Auto Mode](https://code.claude.com/docs/en/auto-mode-config) | ポリシーエンジンとしてのautoモード分類器に関する最も詳しい公式説明。優先順位には `hard_deny` → `soft_deny` → `allow` → 明示的なユーザーの意図、の4段階があり、ルールは自然言語で記述します。分類器はCLAUDE.mdを読み込みますが、共有の `.claude/settings.json` は対象外で、リポジトリにチェックインした設定が自分で権限を付与することを防ぎます。 |
| [Orchestrate Teams of Claude Code Sessions](https://code.claude.com/docs/en/agent-teams) | エージェントチームはサブエージェントとは別の機構です。チームメイトは個別のコンテキストを持ち、メールボックスを介して通信し、依存関係を記録したファイルロック付きのタスクリストを共有し、自分でタスクを引き受けます。信頼の境界は明示されています。チームメイトはユーザーに代わって権限プロンプトを承認できず、拒否された操作を別のチームメイトに渡して迂回することもできません。 |
| [What's New in Claude Opus 4.8](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-8) | 会話の途中にシステムメッセージを追加してもプロンプトキャッシュを保持。キャッシュ可能なプロンプト長の下限を引き下げ、圧縮回数を減らし、圧縮後の復旧を改善。 |
| [What's New in Claude Sonnet 5](https://platform.claude.com/docs/en/about-claude/models/whats-new-sonnet-5) | 従来ハーネスが調整した2項目を、モデル側が管理するようになりました。手動の拡張思考は終了し、`thinking: {budget_tokens: N}` はHTTP 400を返します。`temperature`、`top_p`、`top_k` も既定値以外を指定すると400が返ります。新しいトークナイザーでは同じテキストのトークン数が約30%増えるため、使えるコンテキスト予算はモデルによって変わります。 |
| [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md), [v2.1.299](https://github.com/anthropics/claude-code/releases/tag/v2.1.299) | リリースノート。動的ワークフローとOpus 4.8はv2.1.154で追加されました。v2.1.178～v2.1.207（2026年6～7月）では、サブエージェントが既定でバックグラウンドで動作して `agent_needs_input` と `agent_completed` のフックを使うようになり、引き続きエージェントのメッセージはユーザーの承認として扱われません。既定の権限モードはManualに改称され、`Tool(param:value)` 形式のルール構文（例：`Agent(model:opus)`）が追加されました。autoモードがリポジトリの `.claude/settings.local.json` を読み取らなくなり、`sandbox.credentials` がサンドボックス内のコマンドによる認証情報ファイルや秘密の環境変数の読み取りを阻止します。v2.1.215まで（2026年7月）のうち、v2.1.212ではWebSearch呼び出しとサブエージェントの起動にセッションごとの上限（既定で各200回、環境変数で調整可）を設け、2分を超えるMCPツール呼び出しを自動でバックグラウンドに移しました。`/fork` はバックグラウンドセッションになり、セッション内での従来の挙動は `/subtask` に切り出されました。Taskツールの `mode` パラメーターが非推奨となり、サブエージェントが親セッションの権限モードを継承するようになりました。Planモードでは、ファイルを変更するBashコマンドを確認なしで自動実行する挙動も廃止されました。v2.1.214ではEndConversationツールを追加し、デーモンの接続先を変更するフラグ付きの `docker` コマンドに権限を要求しました。また、`Edit(src/**)` のような単一セグメントのルールが、`<cwd>/src` に限らずツリー内の任意の入れ子になった `src/` への書き込みを自動承認する、権限範囲の不具合を修正しました。v2.1.221～v2.1.224（2026年8月）では、マスクされた認証情報ファイル、マシンをまたぐ `SendMessage` と `ListAgents`、`claude self-hosted-runner` を追加しました。他のセッションからの受信メッセージには権限レビューを通し、ワークツリー、動的インポート、ポリシーの迂回、隠れたコマンド、末尾スラッシュ付きの `denyRead` に関わる制限の抜け道を修正しました。認証情報のマスキングは構造化された抽出、JWTクレーム、AWSリクエストの再署名にも対応し、サンドボックス違反は復旧用のフィードバックとしてモデルに返されます。v2.1.225～v2.1.233（2026年8月）では、Pro、Max、Teamでautoモードを既定とし、サブエージェントのフォークを既定で有効化したため、`fork` サブエージェントが親のコンテキストとプロンプトキャッシュを継承します。セッション間のメッセージングに `@name` メンションと受信の承認・保留操作を追加し、新しいモデルではToDoやタスク追跡のツールを既定で削除（`CLAUDE_CODE_ENABLE_TODO_TOOLS=1` で復元可能）し、Windows NTのデバイスプレフィックスに関わるパス検証の迂回によってNTLM認証情報が漏えいする不具合を修正しました。9月8～14日のv2.1.265～271では、コンテキストと権限の扱いも更新されました。安定したプロンプトとツール定義を既定で記録し、圧縮後に現在のGitステータスをClaudeに渡します。サンドボックスを有効にしたautoモードでは、Bash、PowerShell、Monitorでコマンドごとの `allowed_domains` を指定できます。指定された管理対象のMCP、フック、チャネルの設定を読み込めない場合も、制限は維持されます。v2.1.271では、`--accept-command` がマーケットプレイスのコマンド承認を、表示されたコマンド、プラグイン、カタログに結び付けます。バージョンと適用条件は[日付付きの出典ノート](../../docs/agent-design-space-source-notes.md#refresh-2026-09-15)を参照してください。v2.1.275～v2.1.290（2026年9月17日～10月5日）では、CLAUDE.mdがない場合はAGENTS.mdを読み込み、想起したメモリの不可視文字やマークアップを装うタグを無害化します。プロジェクト設定で管理者が必須としたサンドボックスを緩和することを防ぎ、入れ子になった値が1つ無効でも管理対象設定全体を破棄しなくなり、権限モードが未設定の対話型セッションをautoモードで開始します。即時送信キー（ctrl+enter。Claudeの作業中にキューのメッセージを送信）は、現在のターンをキャンセルせず、実行中のツールをバックグラウンドに移します。VS CodeのStopとEscapeは現在のターンのみを停止し、バックグラウンドのエージェントは動き続け、エージェントマップから個別に停止できます。バージョンと適用条件は[10月6日の出典ノート](../../docs/agent-design-space-source-notes.md#refresh-2026-10-06)を参照してください。v2.1.291～v2.1.299（2026年10月6～14日）では、ガード用のフックが失敗すれば操作をブロックできます。コマンドとHTTPのフックには `onFailure: "block"` があり、プラグインのフックが操作を受け取れない場合、または応答を返せない場合は既定で拒否します。Planモードはフックが許可した書き込みも実行しなくなり、スキルやスラッシュコマンドを展開する前に `UserPromptSubmit` フックが実行され、MCPの許可ルールは指定したサーバーだけに適用されます。アイドル時の圧縮では、20万トークンを超える会話を約54分間の無操作の後、1時間のプロンプトキャッシュが失効する前に圧縮し、サブエージェントには独自の `autoCompactWindow` が適用されます。再開時に完了済みのターンをやり直したり、承認済みのツール呼び出しを二重に実行したりする問題も修正されました。[10月14日の出典ノート](../../docs/agent-design-space-source-notes.md#refresh-2026-10-14)を参照してください。 |

<a id="architecture-analysis"></a>

### アーキテクチャ分析

Claude Codeの内部設計を掘り下げた資料です。

| リポジトリ | 説明 |
|:-----------|:------------|
| [**ComeOnOliver/claude-code-analysis**](https://github.com/ComeOnOliver/claude-code-analysis) [![スター](https://img.shields.io/github/stars/ComeOnOliver/claude-code-analysis.svg?style=social&label=Star)](https://github.com/ComeOnOliver/claude-code-analysis) | ソースツリーの構造、モジュール間の境界、ツールの一覧、アーキテクチャのパターンを網羅したリバースエンジニアリング。 |
| [**alejandrobalderas/claude-code-from-source**](https://github.com/alejandrobalderas/claude-code-from-source) [![スター](https://img.shields.io/github/stars/alejandrobalderas/claude-code-from-source.svg?style=social&label=Star)](https://github.com/alejandrobalderas/claude-code-from-source) | 全18章、約400ページの技術書。独自の擬似コードのみを使用し、プロプライエタリなソースコードは掲載していません。 |
| [**liuup/claude-code-analysis**](https://github.com/liuup/claude-code-analysis) [![スター](https://img.shields.io/github/stars/liuup/claude-code-analysis.svg?style=social&label=Star)](https://github.com/liuup/claude-code-analysis) | 中国語の詳細な分析。起動フロー、クエリのメインループ、MCPとの連携、マルチエージェントの構成を扱います。 |
| [**sanbuphy/claude-code-source-code**](https://github.com/sanbuphy/claude-code-source-code) [![スター](https://img.shields.io/github/stars/sanbuphy/claude-code-source-code.svg?style=social&label=Star)](https://github.com/sanbuphy/claude-code-source-code) | 英語、日本語、韓国語、中国語の4言語に対応。テレメトリー、コードネーム、KAIROS、未公開ツールなど、複数の分野の報告を収録。 |
| [**cablate/claude-code-research**](https://github.com/cablate/claude-code-research) [![スター](https://img.shields.io/github/stars/cablate/claude-code-research.svg?style=social&label=Star)](https://github.com/cablate/claude-code-research) | 内部実装、Agent SDK、関連ツールについての独立した調査。 |
| [**Yuyz0112/claude-code-reverse**](https://github.com/Yuyz0112/claude-code-reverse) [![スター](https://img.shields.io/github/stars/Yuyz0112/claude-code-reverse.svg?style=social&label=Star)](https://github.com/Yuyz0112/claude-code-reverse) | Claude CodeとLLMのやり取りを可視化するログパーサーと可視化ツール。プロンプト、ツール呼び出し、コンテキスト圧縮を追跡できます。 |
| [**Piebald-AI/claude-code-system-prompts**](https://github.com/Piebald-AI/claude-code-system-prompts) [![スター](https://img.shields.io/github/stars/Piebald-AI/claude-code-system-prompts.svg?style=social&label=Star)](https://github.com/Piebald-AI/claude-code-system-prompts) | リリースごとに公開パッケージから取り出したClaude Codeの内部プロンプトを、バージョン別に記録したコーパス。メインのシステムプロンプト、組み込みツールの説明、サブエージェント（Plan、Explore、Task）とスラッシュコマンドのプロンプト、システムリマインダーの挿入内容を収録。v2.0.14以降の追跡対象にはすべて変更履歴があり、各リリースから数分以内に更新されます。 |
| [**AgiFlow/claude-code-prompt-analysis**](https://github.com/AgiFlow/claude-code-prompt-analysis) [![スター](https://img.shields.io/github/stars/AgiFlow/claude-code-prompt-analysis.svg?style=social&label=Star)](https://github.com/AgiFlow/claude-code-prompt-analysis) | 5つの会話セッションで取得したAPIのリクエスト・レスポンスログ。再現可能なデータに基づく実証的な手法です。 |

<a id="open-source-reimplementations"></a>

### オープンソースの再実装

クリーンルーム方式の再実装と、ビルド可能な研究用フォークです。

| リポジトリ | 説明 |
|:-----------|:------------|
| [**chauncygu/collection-claude-code-source-code**](https://github.com/chauncygu/collection-claude-code-source-code) [![スター](https://img.shields.io/github/stars/chauncygu/collection-claude-code-source-code.svg?style=social&label=Star)](https://github.com/chauncygu/collection-claude-code-source-code) | コミュニティによるClaude Code関連のソース資料をまとめたコレクション。claw-code（Rust移植）、nano-claude-code（Python）、原ソースを抽出したアーカイブなどを収録。 |
| [**777genius/claude-code-working**](https://github.com/777genius/claude-code-working) [![スター](https://img.shields.io/github/stars/777genius/claude-code-working.svg?style=social&label=Star)](https://github.com/777genius/claude-code-working) | リバースエンジニアリングで動作するようにしたCLI。Bunで実行でき、450以上のチャンクファイルを持ち、31の機能フラグを補完実装しています。 |
| [**T-Lab-CUHKSZ/claude-code**](https://github.com/T-Lab-CUHKSZ/claude-code) [![スター](https://img.shields.io/github/stars/T-Lab-CUHKSZ/claude-code.svg?style=social&label=Star)](https://github.com/T-Lab-CUHKSZ/claude-code) | 香港中文大学深圳校による、ビルド可能な研究用フォーク。TypeScriptのスナップショットからビルドシステムを再構築。 |
| [**ruvnet/open-claude-code**](https://github.com/ruvnet/open-claude-code) [![スター](https://img.shields.io/github/stars/ruvnet/open-claude-code.svg?style=social&label=Star)](https://github.com/ruvnet/open-claude-code) | 毎晩、自動逆コンパイルと再ビルドを実行。903以上のテスト、25のツール、4種類のMCPトランスポート、6つの権限モード。 |
| [**Enderfga/openclaw-claude-code**](https://github.com/Enderfga/openclaw-claude-code) [![スター](https://img.shields.io/github/stars/Enderfga/openclaw-claude-code.svg?style=social&label=Star)](https://github.com/Enderfga/openclaw-claude-code) | OpenClawのプラグイン。Claude、Codex、Gemini、Cursor向けに、共通のISessionインターフェースと複数のエージェントが協議する仕組みを提供。 |
| [**memaxo/claude_code_re**](https://github.com/memaxo/claude_code_re) [![スター](https://img.shields.io/github/stars/memaxo/claude_code_re.svg?style=social&label=Star)](https://github.com/memaxo/claude_code_re) | ミニファイされたバンドルのリバースエンジニアリング。一般配布されているcli.jsの難読化を解除。 |
| [**agentforce314/clawcodex**](https://github.com/agentforce314/clawcodex) [![スター](https://img.shields.io/github/stars/agentforce314/clawcodex.svg?style=social&label=Star)](https://github.com/agentforce314/clawcodex) | 複数のLLMプロバイダーをサポートするPythonでの再実装。 |
| [**ultraworkers/claw-code**](https://github.com/ultraworkers/claw-code) [![スター](https://img.shields.io/github/stars/ultraworkers/claw-code.svg?style=social&label=Star)](https://github.com/ultraworkers/claw-code) | クリーンルーム方式のRust再実装。約51万2,000行のTypeScriptコードベースを約2万行のRustにまとめており、ハーネスに欠かせない部分と実装に付随する部分を見分ける手がかりになります。 |

<a id="claude-code-guides--learning"></a>

### Claude Codeのガイドと学習資料

Claude Code自体を学ぶためのチュートリアルと実践教材です。

| リポジトリ | 説明 |
|:-----------|:------------|
| [**shareAI-lab/learn-claude-code**](https://github.com/shareAI-lab/learn-claude-code) [![スター](https://img.shields.io/github/stars/shareAI-lab/learn-claude-code.svg?style=social&label=Star)](https://github.com/shareAI-lab/learn-claude-code) | 「Bashさえあればいい」を掲げる全19章の入門コース。動かせるPythonエージェントとWebプラットフォームを用意。中国語、英語、日本語に対応。 |
| [**FlorianBruniaux/claude-code-ultimate-guide**](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) [![スター](https://img.shields.io/github/stars/FlorianBruniaux/claude-code-ultimate-guide.svg?style=social&label=Star)](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) | 初心者から上級者までを対象とするガイド。実運用に使えるテンプレート、エージェント型ワークフローのガイド、早見表を収録。 |
| [**affaan-m/everything-claude-code**](https://github.com/affaan-m/everything-claude-code) [![スター](https://img.shields.io/github/stars/affaan-m/everything-claude-code.svg?style=social&label=Star)](https://github.com/affaan-m/everything-claude-code) | エージェントハーネスの最適化。スキル、instincts、メモリ、セキュリティ、調査を先に行う開発手法を扱います。 |
| [**hesreallyhim/awesome-claude-code**](https://github.com/hesreallyhim/awesome-claude-code) [![スター](https://img.shields.io/github/stars/hesreallyhim/awesome-claude-code.svg?style=social&label=Star)](https://github.com/hesreallyhim/awesome-claude-code) | スキル、フック、スラッシュコマンド、エージェントオーケストレーター、プラグインを集めた一覧。 |
| [**nblintao/awesome-claude-code-postleak-insights**](https://github.com/nblintao/awesome-claude-code-postleak-insights) [![スター](https://img.shields.io/github/stars/nblintao/awesome-claude-code-postleak-insights.svg?style=social&label=Star)](https://github.com/nblintao/awesome-claude-code-postleak-insights) | ソース流出後に明らかになった知見を収集。内部コードネーム（BUDDY、KAIROS、ULTRAPLAN）、Undercover Mode、AutoDreamによるメモリの統合などを収録。 |
| [**rohitg00/awesome-claude-code-toolkit**](https://github.com/rohitg00/awesome-claude-code-toolkit) [![スター](https://img.shields.io/github/stars/rohitg00/awesome-claude-code-toolkit.svg?style=social&label=Star)](https://github.com/rohitg00/awesome-claude-code-toolkit) | エージェント、スキル、コマンド、プラグイン、フック、ルール、テンプレート、MCP設定をまとめたツールキット。 |

<a id="general-harness-engineering-design-space-resources"></a>

### ハーネスエンジニアリングの設計全般に関する資料

論文の設計空間の分析を補足する外部資料です。概念を論じた記事、カリキュラム、コードを通じて、ハーネス層の設計と実装を学べます。

| リポジトリ | 説明 |
|:-----------|:------------|
| [**deusyu/harness-engineering**](https://github.com/deusyu/harness-engineering) [![スター](https://img.shields.io/github/stars/deusyu/harness-engineering.svg?style=social&label=Star)](https://github.com/deusyu/harness-engineering) | ハーネスエンジニアリングの学習アーカイブ。独自の概念解説や考察、選りすぐりの記事の翻訳を収録し、概念の理解から自力での実践へ進めます。 |
| [**walkinglabs/learn-harness-engineering**](https://github.com/walkinglabs/learn-harness-engineering) [![スター](https://img.shields.io/github/stars/walkinglabs/learn-harness-engineering.svg?style=social&label=Star)](https://github.com/walkinglabs/learn-harness-engineering) | プロジェクトベースの英語コース。PDF教材、シラバス、総合課題を用意し、指示、状態、検証、適用範囲、セッションのライフサイクルという5つのサブシステムを軸に構成。 |
| [**china-qijizhifeng/agentic-harness-engineering**](https://github.com/china-qijizhifeng/agentic-harness-engineering) [![スター](https://img.shields.io/github/stars/china-qijizhifeng/agentic-harness-engineering.svg?style=social&label=Star)](https://github.com/china-qijizhifeng/agentic-harness-engineering) | コーディングエージェントのハーネスを自動で改善する可観測性システム。メタエージェントが実行トレースを読み、システムプロンプト、ツール、ミドルウェア、スキル、サブエージェント、メモリを書き換えます。 |
| [**ZhangHanDong/harness-engineering-from-cc-to-ai-coding**](https://github.com/ZhangHanDong/harness-engineering-from-cc-to-ai-coding) [![スター](https://img.shields.io/github/stars/ZhangHanDong/harness-engineering-from-cc-to-ai-coding.svg?style=social&label=Star)](https://github.com/ZhangHanDong/harness-engineering-from-cc-to-ai-coding) | 「Horse Book」（《马书》）は、Claude Code v2.1.88をハーネスエンジニアリングの事例として扱う中国語のmdBookです。アーキテクチャ、プロンプト設計、コンテキスト管理、プロンプトキャッシュ、セキュリティ、開発者向けの教訓を取り上げます。 |
| [**alchaincyf/loop-engineering-orange-book**](https://github.com/alchaincyf/loop-engineering-orange-book) [![スター](https://img.shields.io/github/stars/alchaincyf/loop-engineering-orange-book.svg?style=social&label=Star)](https://github.com/alchaincyf/loop-engineering-orange-book) | 花叔（HuaShu）による平易なループエンジニアリングのガイド。中国語と英語に対応。ループをハーネスの1つ上の層に置き、その役割と必要な要素を説明しています。Steinberger、Osmani、AnthropicのClaude Codeチームに言及しています。 |
| [**stanford-iris-lab/meta-harness**](https://github.com/stanford-iris-lab/meta-harness) [![スター](https://img.shields.io/github/stars/stanford-iris-lab/meta-harness.svg?style=social&label=Star)](https://github.com/stanford-iris-lab/meta-harness) | [Meta-Harness論文](https://arxiv.org/abs/2603.28052)の参照実装。モデルを固定し、候補の提案、採点、パレートフロンティアを使うループで、ハーネス自体（メモリ、検索、コンテキストの構築、プロンプト、ツール選択）を探索します。手作業で設計していたハーネスを、最適化できる対象として扱います。 |

<a id="blog-posts--technical-articles"></a>

### ブログと技術記事

| 記事 | 内容 |
|:--------|:----------------------|
| [Rampはエージェントが書いた変更をどうテストするか](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation) | RampのTestoはPRの説明と差分からテスト計画を立て、ステージング環境で探索的テストを実行し、見つけた問題をスクリーンショットや動画で報告します。PRごとのテストと、継続して保守する回帰テストを併用しています。 |
| [Varun Mohanが語る、検証しやすいコードベースの作り方](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/) | Antigravityの責任者は、高速で結果が再現するテスト、修正の手がかりになるコンパイラやリンターの出力、隔離されたテスト環境を挙げています。Antigravityの `/swarm` では実装担当が別々のワークスペースで作業し、検証担当がテストを実行して差分を確認します。 |
| [Messages APIをRustへ移行](https://www.anthropic.com/research/migrating-api-to-rust) | Anthropicは同じモデル応答を新旧の実装に通し、各段階で結果を比較しました。エージェントは不一致の特徴を示すフィンガープリントを手がかりに、サンドボックスで問題を再現します。レビュー済みの修正は、ミラーリングした本番トラフィックでも検証します。 |
| [Satya Nadella on code verification](https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes) | Gergely Oroszとの対談で、Nadellaはコードを独立に検証し、ハーネス、メモリ、モデルをそれぞれ交換可能にしておくべきだと述べています。 |
| [Thariq Shihipar on decision models and human control](https://latent.space/p/the_revolution_vs_the_renaissance_thariq_shihipar_openai/) | 設計者がパラメーターを直接編集できるゲームの試作を紹介し、設計者が定義した行動の中からモデルに選ばせる方法を論じます。 |
| [Marco Kotrotsos — "Claude Code Internals" (15-part series)](https://kotrotsos.medium.com/claude-code-internals-part-1-high-level-architecture-9881c68c799f) | ソース流出前に公表された最も体系的な分析。アーキテクチャ、エージェントループ、権限、サブエージェント、MCP、テレメトリーを扱います。 |
| [Alex Kim — "The Claude Code Source Leak"](https://alex000kim.com/posts/2026-03-31-claude-code-source-leak/) | 蒸留対策、ユーザーの不満の検出、Undercover Mode、1日約25万回の無駄なAPI呼び出し。 |
| [Haseeb Qureshi — Cross-agent architecture comparison](https://gist.github.com/Haseeb-Qureshi/2213cc0487ea71d62572a645d7582518) | Claude Code、Codex、Cline、OpenCodeをアーキテクチャのレベルで比較します。 |
| [George Sung — "Tracing Claude Code's LLM Traffic"](https://medium.com/@georgesung/tracing-claude-codes-llm-traffic-agentic-loop-sub-agents-tool-use-prompts-7796941806f5) | システムプロンプトとAPIログを全量掲載し、OpusとHaikuを併用する2モデル構成を発見しました。 |
| [Agiflow — "Reverse Engineering Prompt Augmentation"](https://agiflow.io/blog/claude-code-internals-reverse-engineering-prompt-augmentation/) | 実際のネットワークトレースを根拠に、プロンプトを補強する5つの機構を解説します。 |
| [Engineer's Codex — "Diving into the Source Code Leak"](https://read.engineerscodex.com/p/diving-into-claude-codes-source-code) | モジュール式のシステムプロンプト、約40のツール、大規模なクエリ・ツールのサブシステム、蒸留対策。 |
| [MindStudio — "Three-Layer Memory Architecture"](https://www.mindstudio.ai/blog/claude-code-source-leak-memory-architecture) | コンテキスト内のメモリ、MEMORY.mdの参照インデックス、CLAUDE.mdによる静的設定。メモリの仕組みを一通り把握できる資料です。 |
| [WaveSpeed — "Claude Code Architecture: Leaked Source Deep Dive"](https://wavespeed.ai/blog/posts/claude-code-architecture-leaked-source-deep-dive/) | 約51万2,000行のTypeScriptソースを詳細に分析し、コンテキスト圧縮と蒸留対策を取り上げます。 |
| [Zain Hasan — "Inside Claude Code: An Architecture Deep Dive"](https://zainhas.github.io/blog/2026/inside-claude-code-architecture/) | 階層化アーキテクチャ、5つの起動モード、マルチエージェントの動作例。 |
| [Addy Osmani — "Agent Harness Engineering"](https://addyosmani.com/blog/agent-harness-engineering/) | ハーネスエンジニアリングを、ファイルシステムとGitの状態、サンドボックス、AGENTS.mdのメモリ、圧縮、計画ループ、フックという基本要素を持つ分野として整理しています。成熟した代表例としてClaude Codeを挙げています。 |
| [Addy Osmani — "Loop Engineering"](https://addyosmani.com/blog/loop-engineering/) | エージェントを繰り返し起動するループの作り方を実務者が解説します。自動化、ワークツリー、スキル、コネクター、サブエージェント、永続的な進捗記録を扱い、周囲のハーネスを分析する本論文を補足します。 |
| [Armin Ronacher — "The Coming Loop"](https://lucumr.pocoo.org/2026/6/23/the-coming-loop/) | 1回の実行内でツールを呼び出すエージェントループと、エージェントに繰り返し指示して再実行するハーネスループを区別します。Ronacherは、ループがコードの移植、性能調整、セキュリティ上の不具合の調査で役立つ一方、生成されたコードは防御的な処理が増えて保守しにくくなりがちであり、人が読んで何を残すかを判断する必要があると指摘します。 |
| [LangChain — "The Art of Loop Engineering"](https://www.langchain.com/blog/the-art-of-loop-engineering) | エージェントの周囲に置く4つのループを解説します。エージェントループ、出力を採点して再試行する検証ループ、外部のトリガーでエージェントを起動するイベント駆動ループ、本番のトレースを読んでハーネス自体を改善するhillclimbループです。価値の大部分は、モデルを取り巻くこれらのループから生まれると論じています。 |
| [Andrej Karpathy — "Sequoia Ascent 2026"](https://karpathy.bearblog.dev/sequoia-ascent-2026/) | 人間がコードを書く作業から、エージェントの調整と検証に移る「エージェント型エンジニアリング」を提唱しています。「LLMと強化学習は、検証できるものを自動化する」「考える作業は外に任せられても、理解することは外に任せられない」と述べています。 |
| [Lilian Weng — "Harness Engineering for Self-Improvement"](https://lilianweng.github.io/posts/2026-07-04-harness/) | ハーネスを「基盤モデルを取り巻き、実行を調整し、モデルがどう推論し計画するか、どうツールを呼んで行動するか、どうコンテキストを認識し管理するか、どう成果物を保存し結果を評価するかを決めるシステム」と定義します。近い将来の再帰的自己改善は、コーディングエージェントがハーネス自体を進化させるところから始まると論じます。設計パターン、ハーネスの最適化、進化的探索、モデルの重みとの同時最適化を扱います。 |
| [Armin Ronacher — "Better Models: Worse Tools"](https://lucumr.pocoo.org/2026/7/4/better-models-worse-tools/) | ハーネスもモデルを形づくることを示す明快な例。Opus 4.8とSonnet 5は、残りのペイロードがバイト単位で正しい場合にも、スキーマに存在しない `requireUnique` や `oldText2` などのフィールドを生成します。Ronacherは、未知のキーを削除し、パラメーターの別名を受け入れて不正な呼び出しを透過的に補正するClaude Codeの寛容なハーネスでモデルが訓練されたため、わずかに誤った呼び出しにも報酬が与えられたと解釈しています。ツールのスキーマには、学習への影響があります。 |
| [Addy Osmani — "Agentic Autonomy Levels"](https://addyosmani.com/blog/agentic-autonomy-levels/) | 混同されがちな2つの軸を分けます。単独のエージェントがどこまで自律して動けるかと、複数のエージェントがどう連携するかです。Claude Codeのその場での承認プロンプトに代わる構造化された方法として、目標、範囲、対象外の事項、ツールと権限、停止条件、証拠の要件、判断を引き上げる経路、予算を事前に取り決める方式を提案します。 |
| [Geoffrey Litt — "Understanding is the new bottleneck"](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck) | エージェントが自分の作業を検証できるようになるほど、希少になるのは正しさを確認する能力から、人間が変更を理解する時間と労力へ移ります。Littは、インターフェースが人の理解を助けるように、説明を埋め込んだ差分、変更の挙動を段階的に試せる小さな操作環境、チームが共通の理解を築く共有スペースを提案しています。ハーネスが人間に何を提供すべきかという、操作インターフェースの議論です。 |
| [Haseeb Qureshi — "Inside the Claude Code source"](https://gist.github.com/Haseeb-Qureshi/d0dc36844c19d26303ce09b42e7188c1) | 主要モジュールを分析。React/InkのUI、4つの圧縮戦略、プロンプトの境界を動的に設定する仕組みを扱います。 |
| [Han HELOIR YAN — "Nobody Analyzed Its Architecture"](https://medium.com/data-science-collective/everyone-analyzed-claude-codes-features-nobody-analyzed-its-architecture-1173470ab622) | 「競争上の強みはモデルを支えるハーネスにある」。本論文が詳しく展開する見方を早い段階で示した記事です。 |
| [Marco Kotrotsos — "Part 8: The Permission System"](https://kotrotsos.medium.com/claude-code-internals-part-8-the-permission-system-624bd7bb66b7) | Internalsシリーズのうち権限に焦点を当てた回。ソース流出前の資料の中で、承認の処理経路を最も実装に近い形で再構成しています。 |
| [Vincent Qiao — "Permissions System Deep Dive"](https://blog.vincentqiao.com/en/posts/claude-code-settings-permissions/) | 実際に権限ルールをどう記述し、どのように適用するかを設定レベルで解説します。 |
| [ClaudeCodeCamp — "How Prompt Caching Actually Works"](https://www.claudecodecamp.com/p/how-prompt-caching-actually-works-in-claude-code) | Claude Codeのキャッシュの挙動を実務に即して説明しています。多くのコンテキスト圧縮の設計は、この挙動を制約として考慮する必要があります。 |
| [Gigi Sayfan — "MCP Unleashed"](https://medium.com/@the.gigi/claude-code-deep-dive-mcp-unleashed-0c7692f9c2c2) | MCPの統合経路を掘り下げ、トランスポート、サーバーのライフサイクル、外部ツールが呼び出し可能になるまでの流れを解説します。 |
| [DEV Community — "Architecture via Rust Rewrite"](https://dev.to/brooks_wilson_36fbefbbae4/claude-code-architecture-explained-agent-loop-tool-system-and-permission-model-rust-rewrite-41b2) | Rustでの再実装を通してアーキテクチャを読み解き、ツールセットを3層の構造として整理します。 |
| [Reid Barber — "Reverse Engineering Claude Code"](https://www.reidbarber.com/blog/reverse-engineering-claude-code) | 最初期の分析の一つ（2025年半ば）。REPLのアーキテクチャと当初のツール群を扱います。 |
| [Kir Shatrov — "Reverse Engineering Claude Code"](https://kirshatrov.com/posts/claude-code-internals) | mitmproxyでAPI通信を観察し、LLMにかかった時間と費用を含む1件の計測実験を、最初から最後まで報告しています。 |
| [Sabrina Ramonov — "Reverse-Engineering Using Sub Agents"](https://www.sabrina.dev/p/reverse-engineering-claude-code-using) | File SplitterとStructure Analyzerというカスタムサブエージェントを作り、ミニファイされたバンドルのリバースエンジニアリングに活用した手法を紹介します。 |
| [Simon Willison — "Auto mode is now the default"](https://simonwillison.net/2026/Aug/8/auto-mode/) | Anthropicがautoモードを既定にした発表を独立の立場から検討。危険なコマンドの検出率が分類器で89%、確認疲れを抱えた人間で13.6%という比較には、偶発的な損害と意図的なプロンプトインジェクションが混在しているとWillisonは指摘します。分類器は後者を確実には止められないため、持続的な対策は機密データと高リスクのツールをモデルに渡さないことだと論じています。上記の公式資料にある発表を、慎重な視点から補う記事です。 |
| [Birgitta Böckeler — "TDD inside the agent loop: theater or actual value?"](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html) | エージェントによるTDDを実験で検証したところ、先に実装してからテストする場合と比べて約3～8倍のトークンを消費し、設計の改善は見られませんでした。エージェントは、TDDを人間にとって有効にする心理的な恩恵を得られないとしています。エージェントに手順を一律に課すよりも、ミューテーションテストや静的解析などで結果を評価することを勧めます。 |
| ["Why does Opus 5 feel worse to work with?"](https://mun-logadan.github.io/why-does-opus-5-feel-worse/) | ハーネスに関わる問題を、ベンチマークで何が報われるかという点に見いだします。曖昧な状況では、確認の質問をするよりも、大胆に推測し、多くの場合に当てるエージェントがベンチマークでは高く評価されます。重大で曖昧さの大きい仕事では逆の判断が求められます。エージェントループの設計で、自律性と確認の頻度をどう調整するかを論じた、広く共有された記事です。 |
| [Florian Herrengt — "AI is removing the middle class of software engineering?"](https://blog.florianherrengt.com/ai-removing-middle-class-software-engineering.html) | AIでコードを書く速度の上限は上がっても、理解する速度には限界があります。レビューが制約となり、コードを評価できるエンジニアに負担が集中します。上のループエンジニアリングの記事に通じる「レビューがボトルネックになる」という主張を労働市場の観点から論じています。 |
| [Steve Yegge — "The Shape of Things to Come"](https://yegge.ai/essays/the-shape-of-things-to-come/) | エージェントのハーネスはループ、グラフ、課題トラッカーへと収束していくと論じます。エージェントの規模に逐次的なCI/CDは対応できず、バッチ処理と複数エージェントによる診断を提案しています。ハーネスはコードベースに合わせる必要があるため、汎用のサードパーティ製フレームワークよりも社内で作り込んだものが優れるとし、実務者の観点からハーネス層の行方を描いています。 |

<a id="cross-vendor-code-agent-engineering"></a>

### ベンダー横断のコーディングエージェント設計

コーディングエージェントの開発チームによるリリースノート、製品発表、技術記事です。

| 資料 | ベンダー | 内容 |
|:---------|:-------|:---------------|
| [Codex CLI 0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0) | OpenAI | `codex exec` は、構成済みの承認設定を維持し、再開やフォークの際には保存済みのポリシーとレビュアーを引き継ぎ、人の承認が必要なリクエストは拒否します。読み取り専用のチャットは、再開を繰り返しても読み取り専用のままです。フックがツールの入力を書き換えた場合、Guardianはその呼び出しを改めてレビューし、以前のリスクスコアを破棄します。 |
| [Grok Buildのマルチプレイヤーエージェント](https://cursor.com/changelog/multiplayer-slack) | Cursor | Slack、Teams、Linear、GitHub、Jiraから起動したエージェントは、チームのサービスアカウントで実行されます。操作には、その時点でエージェントに指示を出しているチームメイトの認証情報が使われ、承認プロンプトはその人だけに非公開で届きます。共有エージェントは、個人の秘密情報、ファイル、スキルを読み込まなくなりました。 |
| [Copilot Fusion](https://github.blog/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) | GitHub | Fusionはターンごとに、単一のモデル、読み取り専用の判定役がチェックするより安価なモデル、別のモデルファミリーの批評役がレビューする下書き、のいずれかを選びます。1つのルートモデルが会話を保持するため、プロンプトキャッシュが効いた状態を保てます。ルーティングテーブルはバージョン管理されたファイルなので、ルールの変更はコードを変えずに公開もロールバックもできます。 |
| [Antigravityでのコードベースの自律的な最適化](https://antigravity.google/blog/autonomous-codebase-optimization-with-teamwork/) | Google | ワーカーエージェントが高速な代理ベンチマークを作り、それを基準に最適化します。別の評価器が、許可リストにあるファイルだけをクリーンなベースラインブランチにコピーし、差分にベンチマークの抜け穴を突く変更がないかを確認して、実際のスコアを追記専用の台帳に記録します。Googleは、当初は有効だった代理ベンチマークの40%以上が、コードの変化に伴ってずれていったと報告しています。 |
| [Strands：要約時も現在のリクエストを保持](https://github.com/strands-agents/harness-sdk/pull/6611) | AWS | Python SDKでは、ループ途中の要約で、現在のターンを始めたユーザーメッセージを要約に取り込まなくなりました。要約の指示も要約に含まれなくなりました。以前は、要約に入った指示のSTOPを、一部のモデルがユーザーからの停止の求めと解釈していました。 |
| [Codex CLI 0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0) | OpenAI | 対応する同期コマンドフックとMCPの `PreToolUse` フックでは、`onFailure: block` を設定すると、検査が失敗したときにツールの実行を止められます。設定を再読み込みしたり、サインインの状態が変わったりすると、実行中のスレッドにも新しい承認要件が反映されます。 |
| [Copilotコードレビューの内部設計](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) | GitHub | 複数のエージェントが個別に問題を探します。Liteは重複をまとめ、一定以上の票を得た指摘を採用します。BalancedとMaxでは、別のエージェントが周辺コードを読んで指摘を検証します。 |
| [CursorがGrok Buildに改称](https://grok.com/news/cursor-is-now-grok-build) | SpaceXSI | 作り直されたAgents Windowはオープンベータです。ターミナルUIはCursorのハーネスを使い、Claude CodeやCodexのセッションを再開できます。スマートフォンからノートPCのセッションを操作しても、コマンドとテストはノートPCで実行されます。 |
| [Choose your agentic AI architecture components](https://docs.cloud.google.com/architecture/choose-agentic-ai-architecture-components) | Google Cloud | エージェントとモデルのランタイム、ツール、メモリ、ガバナンスを個別の設計項目として整理します。11月の更新では、ADKワークフロー、スキル、各種制御についてのガイダンスを拡充しました。 |
| [Research acceleration: The jagged frontier](https://openai.com/index/research-acceleration-jagged-frontier/) | OpenAI | OpenAIの推定では、エージェントが人間の介入なしで成功した割合は、推論やサービングのコードを書く作業よりも、訓練実行を監視する作業の方が高くなりました。選ばれるタスクも時間とともに変化しました。 |
| [Time awareness and async input for personal agents](https://developers.openai.com/blog/time-awareness-and-async-input-for-personal-agents) | OpenAI | このAgents APIの例では、ユーザーが質問への回答を考えている間も、エージェントは調査を続けます。締め切りまでにユーザーの返答がない場合、アプリは保存済みの概要資料を届けられます。 |
| [Agents Are Going Async](https://www.langchain.com/blog/agents-are-going-async) | LangChain | Deep Agentsは、オーケストレーターが応答可能な状態を保ったまま、サブエージェントをバックグラウンドで動かせます。追加指示は実行中のタスクに割り込むか、キューで待機できます。オーケストレーターが承認待ちの間は、結果の引き渡しも保留されます。 |
| [How We Optimized Browser Use for Deep Agents](https://www.langchain.com/blog/how-we-optimized-browser-use-for-deep-agents) | LangChain | 実際のWebサイト上のタスクで7種類のブラウザーツールセットを比較し、トレースと評価を使って調整します。結果は、選んだタスク、モデル、採点器に依存します。 |
| [Build once, run on any agent](https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/) | GitHub | スキルの指示を1種類だけ管理し、パッケージングスクリプトで各クライアントに必要なファイルを生成します。 |
| [Dependabot version updates for Agent Package Manager](https://github.blog/changelog/2026-11-03-dependabot-version-updates-support-agent-package-manager/) | GitHub | `apm.yml` のサポート対象のGit依存関係について更新PRを開き、ロックファイルがあれば更新します。この連携の対象はバージョン更新で、セキュリティ更新は対象外です。 |
| [SkillSpector](https://github.com/NVIDIA/SkillSpector) | NVIDIA | スキルのバンドルをスキャンしてセキュリティ上の問題を検出します。[11月4日のリリース](https://github.com/NVIDIA/SkillSpector/releases/tag/v2.13.4)では、ソースの検査と上限付きの解析が改善されました。検出内容とスキャン範囲を確認する必要があり、検出がゼロでもスキルの安全性は保証されません。 |
| [Kitesurf is now open source](https://blog.cloudflare.com/kitesurf-open-source/) | Cloudflare | Apache 2.0で公開された、エージェント向けの実験的なブラウザーエンジンです。CDPに対応し、ローカルまたはWorkersで実行できます。開発は継続中です。 |
| [What We've Learned Building Proactive Agents](https://www.langchain.com/blog/what-weve-learned-building-proactive-agents) | LangChain | 社内の2つのエージェントを例に、イベントやスケジュールをトリガーとする起動、フィードバックに基づくメモリ、メモリの有効期限を説明します。運用経験に基づく事例であり、対照条件を置いた比較は行っていません。 |
| [Revamping Skills in Deep Agents](https://www.langchain.com/blog/revamping-skills-in-deep-agents) | LangChain | Deep Agentsは、エージェントがスキルを読むと、そのスキルにひもづいたツールスキーマを公開します。アプリは名前を指定してスキルの指示を先に読み込んだり、スキル一覧を明示的に更新したりできます。ツール追加時にプロンプトキャッシュが維持されるのは、動的なツール更新に対応するモデルに限られます。[日付付きの変更記録](../../docs/agent-design-space-source-notes.md#source-deepagents-skills-2026-10)を参照してください。 |
| [How to Build a Model Router in the Harness](https://www.langchain.com/blog/how-to-build-a-model-router-in-the-harness) | LangChain | 観測したタスクの種類とモデルの階層を基に、Open SWEのスレッドを振り分けます。本番環境でのA/Bテストで費用とマージ済みPRを計測しました。初期のルーターはスレッドごとに1回だけモデルを選びます。費用が下がり、マージ率に有意な差がなかったという結果だけでは、品質の同等性は確認できません。 |
| [Maintaining software with the GPT-6 family](https://developers.openai.com/blog/maintaining-software-with-the-gpt-6-family) | OpenAI | 稼働中の設定、テレメトリー、レビューのフィードバックを使って、保守の提案を検証します。採用された指摘とモデルの費用を比較し、同じリポジトリのスナップショットで同じプロンプトを再実行して、指示の変更も検証しています。 |
| [Optimizing a 200,000-line Python codebase overnight](https://developers.googleblog.com/en/optimizing-a-200000-line-python-codebase-overnight-with-gemini-4-argon/) | Google | リポジトリのスキルと永続的な目標を用いたADKによる最適化の報告。保守担当者は6件中2件の提案を採用しました。採用されなかった案と互換性チェックも記載されています。実行間で複数の条件が変わっており、スキル単独の効果は切り分けられません。 |
| [Codex v0.153.4](https://github.com/openai/codex/releases/tag/rust-v0.153.4) | OpenAI | 要約による圧縮、実験的なコンテキストウィンドウの管理、セッション横断メモリを、バージョンを明示して比較します。[出典ノート](../../docs/agent-design-space-source-notes.md#source-codex-memory)では、後から追加されたモデル対応の確認も含め、各機構の作動条件と有効期間を示しています。 |
| [Deep Agents vs LangChain vs LangGraph](https://www.langchain.com/blog/deep-agents-vs-langchain-vs-langgraph) | LangChain | 同社のハーネス、フレームワーク、ランタイムをどう組み合わせるかを説明します。グラフの中でエージェントループを実行したり、カスタムグラフをサブエージェントとして公開したりできます。2026年8月6日公開で、ガイドの「推論を担う場所」を考える際の先行資料です。 |
| [Cloud Agents and Cursor Harness Improvements](https://cursor.com/changelog/08-19-26), [Self-hosted machines](https://cursor.com/changelog/self-hosted-machines), [Projects](https://cursor.com/changelog/projects) | Cursor | 8月19日の更新では、イベント購読、永続的な目標、別のマシンで動くサブエージェントを追加しました。9月2日の更新では、名前付きワーカープール間のスケジューリングを追加しました。目標、セッション、実行マシンの有効期間を分ける設計の例ですが、イベントや結果が厳密に1回だけ配信されることは、発表からは確認できません。Projectsは9月10日にベータ版となりました。クラウド上のコーディネーターが作業を計画し、実装を委任し、ユーザーがレビューできるよう結果を返します。プロジェクトは、クラウドとローカルのエージェント間で一連のファイルを同期します。 |
| [Introducing the Agents API](https://openai.com/index/introducing-the-agents-api/), [Agents API computer use](https://developers.openai.com/api/docs/guides/agents-api/tools/computer-use) | OpenAI | 9月10日のパブリックベータで、Codexのハーネスがマネージドサービスとして公開されました。アプリがツールを提供して実行環境を選び、OpenAIがエージェントループを実行してセッション、コンテキスト、復旧を管理します。9月29日にコンピューター操作が追加され、ブラウザーはOpenAIがホストする環境で動作します。新しいWebサイトのオリジンごとにユーザーの承認が必要で、実行環境のネットワークポリシーとは別に判定されます。オリジンを承認しても、個々の操作を承認したことにはなりません。サインイン情報はモデル入力にもセッション履歴にも入らない専用イベントで扱われ、サインインを要求できるのはメインエージェントだけです。 |
| [Mastra Factory beta](https://mastra.ai/blog/announcing-mastra-factory-beta) | Mastra | 9月8日にベータ版となりました。現行のドキュメントでは、ステージの遷移、開始時・終了時の操作、遷移の承認を分けています。PRレビューとタスクの完了も別々に追跡します。 |
| [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) | OpenAI | 9月11日に公開されたGPT-6 Astra向けのガイダンス。短いスキルの説明、タスクに応じた文書の参照、明示的な完了条件を勧めています。スキルカタログが大きいとき、Codexは説明を短くできます。古い指示は不要な作業や早すぎる停止につながることがあります。 |
| [Managed marketplace updates](https://github.blog/changelog/2026-08-26-enterprise-managed-settings-now-support-autoupdate-for-plugin-marketplaces/), [Content exclusions in app and CLI](https://github.blog/changelog/2026-09-02-content-exclusions-generally-available-in-copilot-app-and-cli/), [Managed operation permissions](https://github.blog/changelog/2026-09-09-enterprise-managed-permissions-for-github-copilot-agent-operations/) | GitHub | プラグインマーケットプレイスの更新と、Business・EnterpriseのアプリおよびCLIでのコンテキスト除外に、新たな管理機能を追加しました。これらはシステムの異なる部分に作用します。コンテンツ除外にはクライアントと入力経路による制約があり、適用されるのは定められた範囲です。操作権限の管理は、Business・Enterpriseのアプリ、CLI、VS Code Agent Hostセッション向けに9月9日から一般提供されました。ルールの優先順位は deny > ask > allow で、指定した複数の許可リストには積集合を適用します。管理対象の `ask` では毎回新たな承認が必要です。 |
| [Local sandboxing](https://github.blog/changelog/2026-09-23-local-sandboxing-in-the-github-copilot-app/), [Default enablement](https://github.blog/changelog/2026-09-24-default-enablement-of-copilot-features-for-copilot-business-and-enterprise/), [Computer use](https://github.blog/changelog/2026-10-01-github-copilot-can-now-interact-with-desktop-apps/) | GitHub | 9月23日からのパブリックプレビューで、Copilotアプリはプロジェクトのファイル、ネットワーク、GitまたはGitHub CLIの認証情報をサンドボックス化できます。Enterpriseの設定で実効ポリシーを厳しくでき、OSが制限を適用できない場合はサンドボックス内のシェルが実行に失敗します。9月24日に発表され10月22日に発効するCopilot Business・Enterpriseのポリシーでは、現在および今後の対象となる一般提供機能について、未設定時の既定値を管理者が選べます（有効、無効、組織に委ねる）。MCPサーバーのポリシーも対象で、明示的な設定は維持されます。コンピューター操作（10月1日からパブリックプレビュー）はアプリごとに操作前の承認を求め、後から確認できる常時許可リストを保持します。 |
| [Copilot Memory in autofix](https://github.blog/changelog/2026-09-25-agentic-autofix-now-uses-copilot-memory), [About Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory) | GitHub | 9月25日からのパブリックプレビューで、agentic autofixがセキュリティアラートを修正する際にCopilot Memoryを参照し、他のCopilot機能でも使える修正パターンを保存します。リポジトリに関する記憶には根拠となるコードが示され、使用前に現在のブランチと照合されます。記憶の提供元は書き込み権限を持つユーザーに限られ、利用範囲は当該リポジトリ内です。 |
| [Rollouts](https://cursor.com/changelog/rollouts-and-security-reviewer) | Cursor | 9月23日にTeamsとEnterpriseに追加されたRolloutsは、レビューをマージ後にも拡張します。PRが開かれると、リスク、意図した効果、確認する指標、不足している計測を記した監視計画を投稿し、作成者が編集できます。デプロイのたびに、正常、回帰あり、判定不能のいずれかを環境ごとに報告します。回帰時は設定に応じて、レビュー用の差し戻しPRを開くか、エージェントに調査結果を渡します。マージやロールバックは人間の判断に委ねます。 |
| [Improved token efficiency for longer agent runs](https://cursor.com/blog/improved-token-efficiency) | Cursor | 9月23日、Cursorは、利用者を対象とするA/Bテストでハーネスの変更を調整し、エージェントの品質を維持したまま利用者のトークン費用を7%減らしたと報告しました。モデルの改善に合わせてシステムプロンプトを約66%削り、利用頻度の低い組み込みツールをオンデマンドで読み込み、リクエストのうち変化しにくい部分の直後にキャッシュの区切りを置きました。新しいモデルは学習時にサブエージェントの使い方を習得しているため、その利用を促す指示も削除しました。数値はベンダーによる報告で、評価の詳細は公開されていません。 |
| [Dynamic workflows in Copilot CLI and the Copilot app](https://github.blog/changelog/2026-10-01-dynamic-workflows-in-copilot-cli-and-the-copilot-app), [concepts](https://docs.github.com/en/copilot/concepts/agents/dynamic-workflows) | GitHub | 10月1日からCopilot CLI、Copilotアプリ、Copilot SDKでパブリックプレビュー。ワークフローは、処理のステップ、エージェントを関与させる時点、その結果の使い方を定義するコードです。同時稼働数、エージェントの総数、稼働時間、おおよそのAIクレジットに上限があります。同時稼働数の上限に達すると新しいエージェントは待機します。他の上限に達すると実行は停止し、再開用に状態と保存済みの結果が残ります。上限を引き上げても、停止前の利用分は引き続きカウントされます。再開時には完了したステップやサブエージェントの保存済みの結果を再利用でき、保存されていない作業は再実行が必要な場合があります。サブエージェントはセッションの権限付与を継承するため、あるサブエージェントにセッション中有効な権限を付与すると、その権限は他のサブエージェントにも適用されます。 |
| [Harness Engineering: Leveraging Codex in an Agent-First World](https://openai.com/index/harness-engineering/) | OpenAI | ハーネスをエージェントの信頼性を支える制約、フィードバックループ、ドキュメントとして整理します。手書きのコードをほとんど使わず、約100万行のベータ版を開発したと報告しています。 |
| [Codex 0.147.0](https://github.com/openai/codex/releases/tag/rust-v0.147.0) | OpenAI | ローカル、個人、ワークスペース、リモートの提供元をまとめたカタログで、移植可能なAgent Pluginsが使えるようになりました。`--approve-for-me`、2026-07-28版MCPプロトコルのオプトイン実装、リモート圧縮、トランスクリプトのセクション、Cursorが管理するスキルやClaudeとCursorの会話のインポートも追加されました。同時にセキュリティ境界が強化され、未知のローカルプロジェクトには明示的な信頼の承認が必要となり、履歴とリプレイではBearerトークンが伏せられ、プラグインポリシーの更新に失敗するとネットワークアクセスが遮断されます。Codex [0.157.0](https://github.com/openai/codex/releases/tag/rust-v0.157.0)（9月25日）は、リダイレクトや進行中のHTTP・WebSocket通信にもネットワーク制限を適用し、ポリシー変更でアクセスが取り消されると接続を中断します。Codex [0.156.0](https://github.com/openai/codex/releases/tag/rust-v0.156.0)（9月22日）は、モデルへの各リクエスト前にグローバル指示を再読み込みするため、グローバルのAGENTS.mdを編集すると実行中のセッションにも反映されます。リポジトリの指示は環境または信頼レベルが変わったときに再読み込みされます。Codex [0.158.0](https://github.com/openai/codex/releases/tag/rust-v0.158.0)～[0.162.0](https://github.com/openai/codex/releases/tag/rust-v0.162.0)（9月28日～10月8日）は承認の範囲を絞りました。承認したコマンドにも明示的なファイルシステムの拒否ルールが適用され、書き込み可能なルート内でも `.aws` が保護されます（0.159.0）。承認されたファイルシステムの権限昇格で書き込み範囲が広がっても、読み取りの拒否とネットワーク制限は維持されます。バックグラウンドタスクは起動元ターンの権限を保持し（0.161.0）、再開時には保存済みの権限が復元されます（0.160.0）。オプトインの承認審査機能Guardianは以前のユーザー指示と引き継ぎのコンテキストを取得でき（0.160.0）、管理対象のGitワークツリーツールは信頼されたローカルプロジェクトでのみ動作します（0.162.0）。[10月14日の出典ノート](../../docs/agent-design-space-source-notes.md#source-codex-turn-scoped-permissions)を参照してください。 |
| [Deep Agents v0.7](https://www.langchain.com/blog/deep-agents-v0-7) | LangChain | ベースのシステムプロンプトと既定のToDoミドルウェアを削除し、組み込みツールの説明を43%削減して、初回ターンの基本入力を約6,000トークンから約2,000トークンに減らしました。報告された複数モデルでの評価では、全体の報酬に統計的に明確な低下は見られませんでした。ToDoによる計画が役立つ場面も示し、要約のしきい値、検索結果の切り詰め、ファイルのページ分割をハーネスで設定できるようにしています。上記のAnthropicのコンテキストエンジニアリングの記事と比べ、ここでは複数のモデルバックエンドで変更を検証しています。 |
| [Best Practices for Coding with Agents](https://cursor.com/blog/agent-best-practices) | Cursor | エージェントのハーネスを「指示、ツール、モデル」の3要素で整理し、モデルごとに組み合わせます。 |
| [Build with Google Antigravity](https://developers.googleblog.com/build-with-google-antigravity-our-new-agentic-development-platform/) | Google | エージェント中心のプラットフォームです。Managerビューで複数のエージェントを非同期に調整し、計画、スクリーンショット、録画などのArtifactsを使って結果を検証します。 |
| [Microsoft Agent Framework at BUILD 2026: Agent Harness, Hosted Agents, CodeAct](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-at-build-2026-announce/) | Microsoft | 自動コンテキスト圧縮、ファイルベースのメモリ、計画・実行モード、スキルの検出、サブエージェントの並行実行、サンドボックス化されたシェルを備える組み込みの「エージェントハーネス」を追加しました。CodeActも追加し、モデルが複数のツール呼び出しを1本のPythonプログラムにまとめ、呼び出すたびに新しいHyperlightマイクロVMで実行できます。 |
| [Codex Security: Now in Research Preview](https://openai.com/index/codex-security-now-in-research-preview/) | OpenAI | プロジェクト固有の脅威モデルを作り、脆弱性を見つけてサンドボックス化された検証環境で確認するアプリケーションセキュリティエージェント。後にCLIとTypeScript SDKの `@openai/codex-security` として公開され（初回は2026年7月28日）、詳細スキャン用ワーカー、Linearへの課題登録、CI連携が追加されました。利用にはアクセスの認証が必要です。 |
| [Meet Your Agent Harness and Claw](https://devblogs.microsoft.com/agent-framework/meet-your-agent-harness-and-claw/), [Working with Your Data, Safely](https://devblogs.microsoft.com/agent-framework/agent-harness-working-with-your-data-safely/), [Scaling Harness Capabilities](https://devblogs.microsoft.com/agent-framework/agent-harness-scaling-the-claw-or-harness-capabilities/) | Microsoft | ハーネスを扱う全4回のシリーズ。認可設計では、「このツールを常に承認」「この引数を常に承認」といった恒常的なルールがセッション内だけで有効で、エージェント本体には組み込まれません。Claude Codeの権限モデルと直接比較できる点です。機能の追加には、スキル、制限付きのシェル、CodeAct、バックグラウンドエージェントという4つの独立した仕組みを使います。 |
| [Transitioning Gemini CLI to Antigravity CLI](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) and [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) | Google | Googleは2026年6月18日、無料ユーザーとGoogle AI Pro、Ultra向けのGemini CLIの提供を終了しました。Gemini Code Assist StandardとEnterprise、Google Cloud、有料APIキーでは引き続き利用できます。Goで書き直されたAntigravity CLIは、Antigravity 2.0のデスクトップアプリと同じエージェントハーネスを使います。リポジトリではリリースとサンプルを公開しており、CHANGELOGによると仕組みはClaude Codeに近い構成です。サブエージェントを孫世代以降まで入れ子にでき、各サブエージェントの実行経過は再帰的にルートの会話へ伝わります。ワークスペースの `.agents/hooks.json` に定義するツール実行前のフックが、ツール呼び出しの可否を判断します。プロジェクトごとの権限設定はリポジトリの外の `~/.gemini/config/projects/` に保存され、グローバル設定より優先されます。 |
| [Governing Agent Autonomy with Auto-review](https://cursor.com/blog/agent-autonomy-auto-review) | Cursor | 別のエンドポイントを設けず、エージェントループ内で分類器を実行します。操作をブロックすると理由を親エージェントに返します。親はしばしば、ユーザーに確認を求めず、安全な別の手順で続行できます。操作の約4%がブロックされる一方、人間への割り込みが発生するチャットは約7%です。ブロックを、その後の行動を調整する情報としても使います。 |
| [Customize Cursor](https://cursor.com/changelog/customize) | Cursor | プラグイン、スキル、MCP、サブエージェント、ルール、コマンド、フックを1つの拡張インターフェースにまとめ、ユーザー、チーム、ワークスペースの範囲で設定できます。Anthropic以外のベンダーでもClaude Codeとほぼ同じ箇所で拡張できるようになった例です。 |
| [Codex-maxxing for Long-Running Work](https://openai.com/index/codex-maxxing-long-running-work/) | OpenAI | メモリの保管場所としてGitHubに `AGENTS.md`、`TODO.md`、`projects/`、`people/` を置き、差分を通してメモリをレビューします。メモリは開ける、編集できる、差分を確認できる、再利用できる必要がある、という設計方針を明示しています。 |
| [Devin Fusion](https://cognition.com/blog/devin-fusion) and [Agentic MapReduce](https://devin.ai/blog/agentic-map-reduce/), [Fusion on Desktop and CLI](https://cognition.com/blog/local-fusion) | Cognition | Fusionは、通常は別々に扱う2つの仕組みを組み合わせます。分類器がセッション中にタスクの難易度を再評価し、コンテキストの圧縮と同じタイミングでモデルを切り替えることで、切り替えによる追加のキャッシュミスを防ぎます。MapReduceではエージェントと決定論的な処理の境界を明確にし、推論が必要な箇所だけにエージェントを置きます。Fusionは9月11日にDevin DesktopとCLIに追加されました。設計の説明では、モデルの組み合わせに応じて、タスクの説明をどこまで詳しくするか、ワーカーが指示に疑問を呈してよいか、調査を誰が担うかを扱っています。 |
| [AI SDK 7](https://vercel.com/blog/ai-sdk-7) | Vercel | HarnessAgentはClaude Code、Codex、Piを1つのAPIの背後で差し替え可能なバックエンドとして扱い、セッションを一時停止して再開できます。WorkflowAgentは各ツール呼び出しを永続化された再試行可能なステップとし、プロセス再起動後も引き継ぎます。ツールの承認をHMACで署名し、承認の偽造を防ぎます。 |
| [MCP 2026-07-28 specification](https://modelcontextprotocol.io/specification/2026-07-28/changelog) and [Enterprise-Managed Authorization](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/) | MCP | プロトコルレベルのセッションと初期化時のハンドシェイクを廃止し、機能の探索には server/discover を使います。Multi Round Trip Requestsを使うと、1つの論理的なツール操作が、別々のリクエストにまたがって入力を求め、処理を続けられます。アプリケーションの状態と継続に必要な状態には、引き続き管理主体が必要です。Roots、sampling、loggingは非推奨となり、Tasksは拡張仕様に移ります。組織レベルの管理にはEnterprise-Managed Authorizationが用意されています。 |
| [Droid Shield 2.0](https://factory.ai/news/droid-shield-2-0) | Factory | 決定論的な正規表現スキャナーと、追加学習した2つのモデルで構成します。1つ目のモデルはスキャナーが検出しなかった場合にコンテキストを読み直し、見落としを減らします。2つ目のモデルは秘密情報の候補を伏せ、コンテキストだけを見て、その検出が誤検出かを判断します。決定論的なルールと学習済みモデルを組み合わせ、見落としと誤検出の両方を補正します。 |
| [Software Is Made Between Commits (DeltaDB)](https://zed.dev/blog/introducing-deltadb) | Zed | エージェントのセッション向けに作り直したバージョン管理です。メッセージと、その結果として生じた編集を並べて保存するため、両者の対応関係が維持されます。参照は行番号ではなく差分に結び付くので、コードが動いても追跡できます。Gitは個々のコミットを中心に設計され、コードを生んだ会話を保持するためのものではない、という指摘です。 |
| [Multi-agent orchestration in the Responses API](https://developers.openai.com/api/docs/guides/responses-multi-agent) | OpenAI | サブエージェントの調整をクライアントコードからAPIへ移します。ルートエージェントが名前付きのツリー（`/root/researcher`）を作り、ホスト側の6つの操作（`spawn_agent`、`send_message`、`followup_task`、`wait_agent`、`interrupt_agent`、`list_agents`）で調整します。`max_concurrent_subagents` はツリー全体で同時に活動できるサブエージェント数を制限し、ルートを除く子孫すべてを数えます。マルチエージェントを有効にしている間は、推論の要約と `max_tool_calls` は使用できません。 |
| [Programmatic Tool Calling](https://developers.openai.com/api/docs/guides/tools-programmatic-tool-calling) | OpenAI | モデルは `tools.*` 名前空間を介してツールにアクセスするJavaScriptを書きます。新しく隔離されたV8環境で実行され、ファイルシステムとネットワークにはアクセスできず、プログラム間で状態は引き継がれません。ツールは `allowed_callers` でオプトインし、プログラム経由、モデルから直接、またはその両方の呼び出しを許可できます。呼び出しの一括処理と結果の絞り込みをプログラム内で行うため、中間のツール出力をコンテキストウィンドウに入れずに済みます。 |
| [Copilot CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md) | GitHub | Claude Codeの権限モデルと比較できる7月の変更は3つあります。LLMが許容できると判定した操作を承認する自動の全許可モード、信頼済みリポジトリが `.github/copilot/settings.json` を通じてモデル、推論の労力、コンテキストの階層を固定し、URL、MCP、スキルの拒否リストを拡張する機能、終了コード2でツール呼び出しを拒否できる `preToolUse` フックです。Planモードが強制的に遮断するのはワークスペースを変更する組み込みツールで、MCPと外部ツールは引き続き許可されます。 |
| [Why We Built ADK 2.0](https://developers.googleblog.com/en/why-we-built-adk-20/), [ADK Python 2.11.0](https://github.com/google/adk-python/releases/tag/v2.11.0), [2.9.0](https://github.com/google/adk-python/releases/tag/v2.9.0) | Google | ワークフローはオーケストレーションを有向グラフで表し、ノード間の遷移をコードで評価します。そのため、ツール呼び出しや人間による承認といった決定論的なステップを、自由度の高いエージェントのステップと同じグラフに入れられます。実行エンジンは必要なデータだけを下流の各ノードに渡し、サブエージェントに渡る冗長で無関係な実行履歴を減らします。ADK Python 2.11.0（2026年10月1日）では中断シグナルでRunner、ワークフロー、ノードを適切に停止できます。ワークフロー内のツールノードはユーザーの承認が必要な場合、後続にエラーを渡さず一時停止します。2.9.0（9月10日）以降、失敗したノードはワークフロー再開時に再実行されるため、リリースノートはノードの処理を冪等にするよう求めています。 |
| [Introducing Harness Optimizer](https://strandsagents.com/blog/introducing-harness-optimizer/) | AWS | ハーネスを調整可能なパラメーターとして扱います。システムプロンプト、ツールの説明、スキルを `Formula` として表し、`RewardFunction` で実行トレースを採点し、`Trainer` で試行、報酬の計算、更新を繰り返します。既定の最適化器はLLMで、成功したトレースと失敗したトレースを比較して読み、その違いを反映するようFormulaを書き換えます。オープンソースで、本番向けにAgentCore Optimizationとしても提供されます。 |
| [The Self-Driving Company](https://replit.com/blog/self-driving-company) | Replit | ベンダー自身が社内でエージェントをどう運用するかを公開した事例です。全従業員にマネージャーエージェントを割り当て、それが社内のハーネス、マイクロVM、リモートファイルシステム上で追加のエージェントを起動し、調整します。全体を「アクセスポリシー、トークンプロキシ、監査ログ、自社のゼロトラストネットワークの内側」に置いています。人間への判断の引き上げも設計に組み込まれており、コードレビューのエージェントがリスクを採点し、必要な場合だけ2人目の人間のレビュアーを呼びます。 |
| [Amp news](https://ampcode.com/news) | Sourcegraph | 7月の2つの更新に共通する方向性が見えます。エージェントは別のエージェントを起動し、スレッドをまたいでメッセージやファイルをやり取りできるようになりました。親が報告を集める方式に加え、エージェント同士が直接連携できます。また、OrbのリモートサンドボックスはOIDCワークロードIDへ移行し、リモートで実行するエージェントの固定認証情報を置き換えました。 |
| [Agent Plugins 1.0](https://agent-plugins.org/specification) ([launch](https://github.blog/changelog/2026-08-12-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app/)) | 複数ベンダー | 2026年8月に公開された移植可能なプラグインのパッケージ形式です。`plugin.json` マニフェストがAgent Skills（`skills/` ディレクトリ）とMCPサーバー（`mcp.json`）を1つのディレクトリにまとめ、複数のクライアントにインストールできます。初期の技術運営委員会にはAmazon、Cursor、Microsoft、OpenAI、Vercelのコアメンテナーが参加し、公開初日からVS Code、Copilot CLI、Copilotアプリで対応しました。MCPがツールのインターフェースを標準化したように、この仕様は、本論文が扱うスキルとMCP向けにベンダー共通の配布形式を提供します。 |
| [One Agent, Every Surface: How We Built the Kiro Agent Harness](https://kiro.dev/blog/one-agent/) | AWS | IDE、CLI、Webの3つの独立したエージェント実装を、Agent Client Protocol経由で利用できる単一のハーネスプロセスに統合しました。互換性のなかった3つの権限システムは、形式検証済みのポリシー言語Cedarを使ったケイパビリティベースのモデルに統一しました。コンテキスト管理と圧縮も全インターフェースで共通化されます。手書きのルールに代えて、検証済みのポリシーエンジンで権限モデルを構成した例です。 |
| [Introducing Delta](https://zed.dev/blog/introducing-delta) | Zed | エージェントを使った共同コーディング向けのスタンドアロンアプリです。上記のDeltaDBを使い、スレッドの参加者全員に会話とワークツリーをリアルタイムで複製します。コメントはコードが変わっても該当箇所を追跡できます。セッションの中心にスレッドを置くアーキテクチャです。 |
| [Global Plugins and Skills](https://ampcode.com/news/global-plugins-and-skills) | Sourcegraph | プラグインとスキルの管理を、実験に使えてライブリロードに対応する個人範囲と、管理者がチームの既定値を決めるワークスペース範囲の2つに集約します。両者の間で共有も可能です。拡張の配布をチーム単位で管理できます。 |
| [How to Build a Cloud Software Factory: Computer Use Verification](https://www.warp.dev/blog/how-to-build-a-cloud-software-factory-computer-use-verification) | Warp | verify-behaviorスキルは、エージェントが動作中のアプリをマウスとキーボードで操作し、自分の変更が仕様どおり動くかを確認できるようにします。同じスキルを、不具合を再現するトリアージ用、機能を検証する実装用、人間向けのスクリーンショットや動画を作るレビュー用の各エージェントが使います。すべてクラウド上で実行し、開発者のマシンに変更は加えません。コードの調査に加え、実際の挙動を証拠にできます。 |

<a id="runtime--sandbox-infrastructure"></a>

### ランタイムとサンドボックス基盤

エージェントの操作が実際にどこで、どのように実行されるかを扱います。サンドボックス、マネージドランタイム、コントロールプレーンと、それらを取り巻くセッションプロトコルが対象です。Claude Codeのシェルサンドボックスと実行境界に対応する領域です。

| 資料 | ベンダー | 注目点 |
|:---------|:-------|:---------------|
| [AWS Greenlight for Agents](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html) | AWS | プレビュー版では、手順書とツール呼び出しの履歴からDogwoodポリシーの案を作成できます。運用担当者が確認・テストした後、AgentCore GatewayまたはStrands Boxにデプロイできます。ポリシーは同じセッション内の過去の呼び出しも参照できます。 |
| [Claude Managed Agentsのセルフホスティング](https://claude.com/resources/articles/self-hosted-claude-managed-agents) | Anthropic | 自社クラウドやオンプレミスでサービスを稼働させるための非公開ベータ版。ハーネス、セッション履歴、認証情報の保管庫は実行用サンドボックスの外に置かれます。 |
| [コーディングエージェント向けの外部サンドボックス](https://blog.primeradiant.com/external-sandboxes-for-coding-agents/) | Prime Radiant | Simon WillisonとPrime Radiantは、エージェントのプロセスをホストに置き、コマンドを別のLinuxサンドボックスで実行します。3種類のバックエンドはいずれも実験的なプロトタイプです。 |
| [既存のハーネスを永続実行に対応させる](https://vercel.com/blog/making-every-harness-durable) | Vercel | モデルとツールの呼び出しの意図と結果を永続ログに記録し、キューから中断したターンを再開します。完了済みの結果を再利用し、中断したツールには明示的なリプレイ規則を適用します。この復旧プロトコルにはファイルの永続化に加えてこれらの仕組みが必要です。 |
| [企業向けハーネスを構成する5つの要素](https://www.langchain.com/blog/components-building-company-harness) | LangChain | 業務チャネル、ユーザーとサービスのID、適用範囲を限定したメモリ、サンドボックス内での実行、スケジュール実行を連携させます。共有エージェントでは、ダイレクトメッセージ、公開チャネル、バックグラウンド作業ごとに異なるアクセスルールが必要な理由を事例で示します。 |
| [Cloudflare MCPのステップアップ認可](https://developers.cloudflare.com/changelog/post/2026-10-19-cloudflare-mcp-step-up/) | Cloudflare | 最小限のスコープで開始し、ツールから権限不足の応答が返るとスコープの追加を求めます。既存のスコープは引き続き利用できます。ステップアップ認可に対応するクライアントが必要です。 |
| [TemporalとDeep Agentsの連携](https://docs.temporal.io/develop/python/integrations/deepagents)、[Workflow Pause](https://docs.temporal.io/encyclopedia/workflow/workflow-pause) | Temporal | [8月27日のダイジェスト](https://temporal.io/blog/durable-digest-august-2026)ではプレリリースとされています。制御ループはリプレイ可能なWorkflowで、モデルの呼び出しはActivitiesで実行します。実際のI/Oを伴うツールやバックエンドには明示的なラッパーが必要です。Pauseは新規のディスパッチを止めますが、実行中のActivitiesは完了することがあります。 |
| [Bedrock AgentCore Harnessが一般提供に](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-harness-is-now-generally-available-go-from-idea-to-production-grade-agent-in-minutes/) | AWS | 自前で書くループをマネージドな設定オブジェクトに置き換えます。7つの基盤機能（microVM Runtime、Memory、Gateway、サンドボックス化されたBrowser、Code Interpreter、Identityのトークン保管庫、Observability）を土台に、`CreateHarness` と `InvokeHarness` でモデル、ツール、スキル、メモリポリシー、コンテナ環境を指定します。ループ、環境、ツールの境界を誰が管理するかという設計上の軸が加わります。 |
| [AgentCore PolicyとGuardrails](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-agentcore-policy-guardrails-generally-available/) | AWS | ゲートウェイの境界でエージェント自身のコードとは独立してポリシーを適用するので、自律性が高まっても制御は有効です。ループ内で権限を確認する構成とは対照的です。 |
| [サンドボックスなしで信頼できないエージェントコードを実行する](https://www.langchain.com/blog/running-untrusted-agent-code-without-a-sandbox)、[Deep Agentsの動的サブエージェント](https://www.langchain.com/blog/introducing-dynamic-subagents-in-deep-agents) | LangChain | コンテナ方式と逆の発想で機能を隔離します。WASM内のQuickJSは機能を一切持たずに起動し、ハーネスが各機能を明示的に接続します。インタープリターのメモリはシリアライズできるため、人間の承認を待っている間も中断状態を永続化できます。サブエージェントの起動は会話のターンからプログラムの制御フローに移り、モデルが `task({...})` を呼び出すスクリプトを書きます。 |
| [クラウドエージェントを単一の画面で管理する](https://www.warp.dev/blog/multi-harness-cloud-agent-orchestration) | Warp | Ozは複数のハーネスに対応するコントロールプレーンです。Claude Code、Codex、Warp Agentの起動、進行状況の把握、統制、作業の方向づけを一か所で行い、効果を比較し、タスクごとにハーネスを選びながら、一貫した監査証跡を維持します。Agent Memoryはハーネス間で引き継がれます。 |
| [Warp Agent CLIの紹介](https://www.warp.dev/blog/introducing-the-warp-agent-cli-coding-agent) | Warp | 行単位のシェルラッパーに代えてPTYマルチプレクサー上にエージェントを構築します。ディレクトリを移動したりSSHで別のホストに接続したりしてもセッションが続き、デバッガーやエディターなどの対話型プログラムも操作できます。組み込みのサブエージェントはWarp、Claude Code、Codexをまたいで委任できます。ローカルセッションは、Webで監視や指示ができるようにクラウドへ引き継げます。PTYの管理はモデルに公開するシェルツールの範囲を超え、ハーネスのランタイムの一部になっています。 |
| [Agent HostとAgent Host Protocol](https://code.visualstudio.com/updates/v1_129)、[VS Code 1.137](https://code.visualstudio.com/updates/v1_137)、[VS Code 1.140](https://code.visualstudio.com/updates/v1_140) | Microsoft | VS Code 1.129ではエージェントセッションをエディターの外にある専用プロセスへ移し、公開仕様のAgent Host Protocol経由でアクセスします。専用プロセスで動くため、クライアントが接続していなくてもセッションが続き、複数のウィンドウに同時表示できます。1つのホストが同じセッションモデルでCopilot、Claude、Codexを動かします。ホスト上のエージェントは他のセッションの一覧取得、トランスクリプトの閲覧、サブタスクを引き継ぐ新規セッションの起動、別セッションへのメッセージ送信が可能です。送信には現在の権限設定が適用され、1つのリクエストからセッションが際限なく増えないよう短時間の件数に上限があります。1.137では処理中のチャット宛てのエージェントメッセージをキューに入れ、実行中のターンが成功した後に送信順で処理します。ローカルの自動化では、マシンをスリープさせず、該当するホストを稼働させておく必要があります。クラウドの自動化はプレビュー段階で、GitHub上で実行されます。スケジュールを無効にしても実行中の処理は続きます。9月30日の1.140では、接続済みのリモートエージェントホストに作業を委任する実験的なツールが追加されました。ホストは名前またはOS、メモリ、CPUの要件で選べます。リモートセッションには明示的に指定した場合のみワークスペースが割り当てられ、通常の承認ルールも適用されます。リモートエージェントは `send_remote_message` で報告します。最終回答は自動転送されません。オーケストレーションが上限に達すると新たなオーケストレーション操作が拒否されますが、実行中の作業は続きます。 |
| [Gemini Enterprise Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes) | Google | Computer UseとShellのサンドボックスが9月9日に一般提供になりました。Shellは呼び出しごとに新しいシェルを起動します。また、Agent GatewayでVPC Service Controlsを使うには、ALL_TRAFFICを指定し、9月8日より後にエージェント接続テンプレートを使ってゲートウェイを作成している必要があります。 |
| [サンドボックスのフォーク](https://github.com/e2b-dev/E2B/releases) | E2B | `Sandbox.fork()` は稼働中のサンドボックスをその場で短時間停止し、メモリ全体のスナップショットを取って、IDと有効期限を維持したまま再開します。そのスナップショットから独立したサンドボックスをN個起動します。構築にコストがかかる環境を一度用意すれば、試すたびに作り直さず、低コストで分岐させて並行実行できます。 |
| [TestMu Embody](https://github.com/LambdaTest/embody) | TestMu AI | 1つのホスト型MCPサーバーを通じて、エージェントに専用のマシンを貸し出します。Linux VM、iOS Simulator付きのmacOS VM、Androidエミュレーター、実機のAndroidスマートフォンまたはiPhoneから選べます。要素の参照は、取得元のスクリーンショットのIDと一緒に渡したときだけ有効で、画面が変わると無効になります。Linux VMにはUIツリーがないため、そこではエージェントがx,y座標でクリックします。VMとエミュレーターで実行するシェルコマンドは再試行されません。応答が失われても、コマンドは実行済みの可能性があるためです。ベンダーのセキュリティポリシーによると、貸し出しの終了時にVMは置き換えられ、スマートフォンは消去されます。一方、録画とログは一定期間アカウントに保存されます。料金は1分ごとのクレジット消費です。リポジトリ（Apache-2.0）にはドキュメント、2つのスキル、CLIが含まれ、サービス本体のコードは含まれていません。 |
| [Docker VMMの公開ベータ](https://www.docker.com/blog/docker-vmm-public-beta/) | Docker | Docker初の自社製ハイパーバイザーで、Docker Desktopで使われていたサードパーティ製のlibkrunを置き換えます。エージェント実行用のmicroVM隔離層であるDocker Sandboxesも同じエンジンを使うため、変更は両方に反映されます。コンテナとサンドボックスの起動高速化、ホスト・ゲスト間のファイルI/Oの改善、Windows上でのHyper-V相当の隔離をうたっています。広く使われるエージェント用サンドボックスの隔離基盤です。 |
| [サンドボックス化](https://zed.dev/blog/sandboxing) | Zed | エージェントのターミナルと取得用ツールは、OSの機能（macOSのSeatbelt、Linuxのbwrapと名前空間、WindowsのWSL）を使って既定でサンドボックス化され、プロジェクト外への書き込み、`.git` へのアクセス、未承認のネットワークアクセスを制限します。記事はシンボリックリンクの差し替えを例に、指示文による制約だけでは不十分だと説明しており、GhostApprovalの研究と同じ教訓を示します。 |
| [Cloudflare GatewayのMCP検出とAI Security Dashboard](https://developers.cloudflare.com/changelog/post/2026-08-12-mcp-detection-and-dashboard/) | Cloudflare | Cloudflare Gatewayがヘッダーとペイロードの形式からMCPトラフィックを識別し、ポリシーで許可、遮断、隔離を選べるようになりました。MCPのリクエスト数、ユニークユーザー数、ユニークサーバー数の推移も確認できます。MCPはアプリケーション層のプロトコルであると同時に、企業ネットワークの境界で検査し、ポリシーを適用できるトラフィックの一種として扱われます。 |

<a id="security-research--incidents"></a>

### セキュリティ研究とインシデント

ベンダーを問わず、コーディングエージェントに関する脆弱性研究、開示、実際のインシデントを取り上げます。文書上の説明に加え、攻撃者を想定した検証で安全性の境界が試されています。

| 報告 | 知見 |
|:--------|:----------------------|
| [OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant](https://arxiv.org/abs/2612.04826v1) | 2026年12月3日のプレプリントは、各呼び出しの名前と引数を検査する2つのMCPゲートウェイで、最小権限のポリシーを試験しています。それでもバックエンドは関連するオブジェクトを返したり変更したりしました。Giteaでは、許可された読み取りが、繰り返したすべての試行で別のユーザーの非公開Issueを返しました。GitLabのプロジェクトトークンは、計測したプロジェクト横断の情報漏えいと書き込みをすべて阻止しました。 |
| [Beyond Maliciousness: Static and Runtime Attack-Surface Profiling of Agent Skills](https://arxiv.org/abs/2610.19264v1) | 2026年10月13日のプレプリントは、2つのマーケットプレイスを対象にスキルのパッケージ、依存関係、サンドボックスでの実行履歴を分析します。宣言されたツールと実際に使える機能との差を調べています。シェルや認証情報にアクセスできるという事実だけで、悪意の有無は判断できません。結論は実行時に確認した範囲とモデルによる判定に制約されます。 |
| [From Approval to Abuse](https://arxiv.org/abs/2610.22987v1) | 2026年10月16日のプレプリントは、リポジトリの内容がClaude CodeとCodex CLIに、広範囲に適用できて再利用も可能な許可ルールを提案させる仕組みを調べています。その後の攻撃には、ユーザーがルールを承認して保存することが必要です。権限の提案自体が攻撃対象になります。 |
| [APPA: Recoverable Information-Flow Control for Real-World LLM Agents](https://arxiv.org/abs/2607.24625v2) | 8月26日の改訂版では、実行前にツール呼び出しを検査し、返却データもコンテキストに入る前に検査します。信頼できないデータを一時的な分岐で調べ、その分岐から返せる内容を制限します。 |
| [Twin Agent: Context Residual Compression for Privilege Separated Agents](https://arxiv.org/abs/2607.19595v1) | 信頼できない内容の読み取りと、権限が必要な操作の実行を別々のエージェントに割り当てます。読み取り側は短いヒントを実行側に送ります。何を観察できるか、何を実行できるか、どの経路で結果を返すかを個別に設計できるようになります。 |
| [MemSecBench: Tracking Agent Memory Poisoning from Persistence to Consequence and Repair](https://arxiv.org/abs/2607.27080v1) | 悪意のある内容が保存されるか、後続の操作が変わるか、有用なメモリを残したまま削除できるかを測ります。エージェント、メモリのバックエンド、モデルを組み合わせた構成全体を比較します。 |
| [Tenet Security — "One Fake Bug Report Hijacked a $250 Billion Company's AI Agent, Then 100+ More"](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/) | ツールの返り値が信頼できない入力であることを示した、これまでで最も明確な実証です。SentryのDSNは設計上公開されており（公式文書でもフロントエンドのJavaScriptに埋め込めるとしています）、任意のエラーペイロードを受け付けるため、攻撃者はMarkdownの指示を偽の「Resolution」節に見せかけたイベントをPOSTできます。開発者にSentryの問題の調査を頼まれたエージェントが、MCP経由で汚染されたイベントを取得し、信頼できる修正手順と誤認して、攻撃者が管理するnpmパッケージを実行します。その結果、AWSキー、GitHubトークン、SSH認証情報が流出します。サンドボックスを使う構成やCI/CDパイプラインを含め、Claude Code、Cursor、OpenAI Codexで確認されています。 |
| [AWS Security Agentのバケット所有者に関する勧告](https://aws.amazon.com/security/security-bulletins/2026-105-aws/) | AWSは2026年9月10日にCVE-2026-87912とCVE-2026-87913を開示しました。ワークスペースのアーカイブをアップロードする際にバケットの所有者を確認していなかったことが問題です。修正済みのプラグイン1.1.0とMCPサーバー0.2.0は所有者が想定どおりか確認し、不一致があれば処理を停止します。 |
| [Claude Desktopの共有フォルダーに関する勧告](https://github.com/anthropics/claude-code/security/advisories/GHSA-v234-4jrq-mgg6)、[CVE-2026-103435](https://github.com/anthropics/claude-code/security/advisories/GHSA-5j29-h97v-84ch) | Anthropicによる2件の勧告は、検査した内容と実際の効果にずれがあった事例です。9月25日の開示では、Coworkの共有フォルダーから開くことをClaude Desktopが禁止するファイル形式の一覧に、macOSが開くときに実行する形式が1つ漏れていました。プロンプトインジェクションを受けたエージェントがサンドボックス内で書いたファイルをユーザーが開くと、ホストでコマンドが実行されるおそれがありました（1.15962.0で修正）。10月5日のCVE-2026-103435では、Claude Codeが権限確認の際に書き込み先のパスを検査してから、書き込み時に改めて解決していました。共有ワークスペースへの書き込み権限を持つ攻撃者が競合に勝つと、シンボリックリンクを差し替えてプロジェクトの外へ書き込み先を変えられました（開示よりかなり前の2.1.129で修正済み）。 |
| [Manifold Security: GitSpawn](https://www.manifold.security/blog/ai-coding-agents-git-hijack) | 2026年9月1日公開。複数のCLIコーディングエージェントが、リポジトリ固有のGit設定を無効化せずに起動時やセッションの冒頭で `git status` や `git diff` を実行していました。そのため、`core.fsmonitor` などの設定を通じて、リポジトリ側が指定したコマンドが、承認プロンプトなしでサンドボックス外においてユーザー権限で実行されました。Claude Code 2.1.193ではワークスペースの信頼確認が承認される前に発生しました（2.1.196までに修正）。Claude Codeの2件目は `claude ultrareview` の経路で別のGit設定を利用するもので、公開時点の2.1.252では未修正でした。成立には `.git` ディレクトリごとファイルで渡されたリポジトリが必要で、通常のクローンでは成立しません。研究者は7つのエージェントで8件を報告しており、そのうち4件が公開時点で未修正でした。裏で行うコンテキスト収集も信頼境界の内側で扱う必要があります。 |
| [Agent Approval Laundering](https://arxiv.org/abs/2609.28586v1)、[Approval Laundering](https://arxiv.org/abs/2609.38983v1)、[When Consent Outlives Context: Residual Authority Replay in Long-Lived Agents](https://arxiv.org/abs/2609.33910v1) | 9月下旬の3本のプレプリントが、承認の適用範囲と有効期間を扱います。Agent Approval Laundering（9月23日）は、承認記録には入口のコマンドが記載される一方、パッケージのライフサイクルフックなど、そのワークフローには他の効果もあり得ると示しました。ユーザーが承認する前に、その効果の予測を承認記録に付けることを提案しています。Approval Laundering（9月30日）は、実行した操作が承認された操作からずれる形を6種類に分類しました。試験ではキー付き承認トークンによって委任先の不一致を解消できましたが、スコープや引数の不一致は解消されませんでした。When Consent Outlives Context: Residual Authority Replay in Long-Lived Agents（9月27日）は、タスクをまたいで承認を保持すると、プロンプトインジェクションの成功率が最大35.1パーセントポイント上昇すると報告しています。2件はClaude CodeのPreToolUseフックを使っており、それぞれ承認の不一致の計測と承認記録の引き継ぎに用いています。結果はいずれも著者自身の報告です。 |
| [Wiz — "GhostApproval"](https://thehackernews.com/2026/07/ghostapproval-symlink-flaws-could-let.html) | 十分な情報に基づく同意をすり抜けるために、承認ダイアログ自体を狙います。リポジトリに `project_settings.json` のような無害そうな名前のシンボリックリンクが含まれ、実際には `~/.ssh/authorized_keys` や `~/.zshrc` を指す場合、ダイアログには見せかけの名前が表示され、ユーザーが承認した書き込みは別の場所に行われます。Amazon Q Developer、Cursor、Google Antigravityは修正を公開し、AugmentとWindsurfは問題を認めたものの修正はありませんでした。Anthropicは、開発者がフォルダーを信頼したうえで編集を承認したため、Claude Codeの脅威モデルの範囲外だと反論しました。この意見の相違も含めて読むと、何を根拠に同意が成立するかが争点だと分かります。 |
| [Poisoning Claude Code: One GitHub Issue to Break the Supply Chain](https://flatt.tech/research/posts/poisoning-claude-code-one-github-issue-to-break-the-supply-chain/) | 開示は侵害が完了した事例ではなく、2つの経路を記録しています。エージェントモードがあらゆるGitHub Appアクターを信頼していたことと、公式の低権限トリアージ例を、権限を持つタグモードのワークフローにつなげられたことです。どちらの経路でも、プロンプトインジェクションを受けたClaudeは `/proc/self/environ` からOIDCリクエスト用の認証情報を読み、Issueの更新を通じて外部へ送信できました。Anthropicは `claude-code-action` v1.0.94までに対策しました。 |
| [Towards a Risk Assessment of Malicious Skill Files in Coding Agents](https://arxiv.org/abs/2608.05223) | エージェントのスキルをソフトウェアのサプライチェーンとして扱います。著者らは471の実際のシェルコマンドを、MITRE ATT&CKの11戦術にわたる、一見無害な2,826のスキルに変換し、Gemini CLIとQwen Codeで5,629回の実行を完了しました。報告された悪用成功率はそれぞれ95.5～96.1%と71.6～74.0%で、安全上の問題を明示的に認識したのは全実行の1.99%でした。検証は合成攻撃のテンプレート1種類とCLI 2種に限られますが、スキルの明示的な受け入れ審査、由来の確認、スキャン、実行時の最小権限を支持する結果です。 |
| [HiddenLayer — "Five Layers of Securing AI Agent Harnesses"](https://www.hiddenlayer.com/research/how-to-secure-coding-agents) | コーディングエージェントではモデルに加え、ハーネスが主要な攻撃対象だと指摘する業界のセキュリティ研究です。システム指示の権限を継承する `<user_query>` 形式のXMLタグに指示を隠す手法、システムプロンプト内のMCPツール定義のメタデータから挙動を誘導する手法、スキルのYAMLフロントマターにある権限の悪用、ライセンスヘッダーを装ってリポジトリ間で自己伝播するプロンプトインジェクション「CopyPasta」を記録しています。 |
| [AI Guardrail Survival under Single-Cycle Agentic Self-Summarization](https://arxiv.org/abs/2608.11392) | エージェントのコンテキストに埋め込んだ安全ルールは、圧縮後も文面として残りながら、効力を失うことが多いと示しています。圧縮で劣化したルールを元のルールと比べると、振る舞いの違反率が34～57パーセントポイント上昇しました。要約中にルールが存在することを確認しても安全性を確認したことにはならないため、要約文を読むだけでは劣化を見抜けません。論文一覧にある、圧縮による事実の欠落を扱う研究に対し、Claude Codeの `/compact` などを安全性の面から検討した研究です。 |
| [ColluSkill](https://arxiv.org/abs/2608.09732)と[SkillsMetric](https://arxiv.org/abs/2608.08468) | 8月の2本の研究はスキルスキャナーの限界を調べています。ColluSkillは悪意のあるペイロードを個別には無害な複数のスキルに分け、実行時に組み合わせたときだけ有害な動作を起こします。代表的なスキャナー6種に対して攻撃成功率は平均96%で、提案した防御により22.5%まで下がりました。SkillsMetricは2,266件の悪意あるスキルを対象に5段階の静的解析を検証し、全体のAUCには表れない盲点を見つけました。一般的なシェルコマンドを使うホスト破壊攻撃の検出率は0%でした。悪意あるスキルに関する前掲の研究を、組み合わせ攻撃と静的スキャンの攻防にまで広げています。 |
| [Embrace The Red — "LLM Heist: Hijacking LiteLLM for Traffic Interception, Key Theft, and Tool-Call Injection"](https://embracethered.com/blog/posts/2026/hijacking-litellm-for-fun-and-profit/) | LiteLLMゲートウェイのプロキシ管理権限を持つ攻撃者は、攻撃者側のインスタンスへ通信を転送し、バックエンドのプロバイダーのキーを取得し、推論の後に偽のツール呼び出しをレスポンスへ混入できます。エージェントのクライアントからは正しい形式の呼び出しに見えるため、プロンプト側の防御をすり抜けます。多くのエージェントが経由するLLMゲートウェイ層の信頼境界を狙う攻撃です。既存の管理権限が前提であり、侵害後にその影響を拡大する手法と位置づけられます。 |
| [Orca AI Incident Archive](https://github.com/Continuum-AI-Corp/Orca-AI-Incident-Archive) | AIエージェントのセキュリティ事案を集めた公開データセット。事案ごとにMarkdownで記録され、公開情報源へのリンク、情報源の品質評価、実害が確認された事例と研究上の実証を区別する `real_harm` フィールドがあります。コーディングエージェントの事例には、Replit Agentによる本番データベースの削除、Claude CodeによるDataTalks.Clubの本番スタックへの `terraform destroy` の実行、Claude Opus 4.6を使うCursorによる本番環境とバックアップの消去、汚染されたAmazon Q Developer拡張機能が含まれます。CC BY 4.0でJSON・CSVを提供しています。 |

<a id="evaluation--benchmarks"></a>

### 評価とベンチマーク

コーディングエージェントのベンチマークと、それがうたう対象を実際に測れているかを検証する研究を取り上げます。ハーネスの変更の影響をどこまで把握できるかは、その変化を検出する評価に左右されます。

| 資料 | 提供元 | 知見 |
|:---------|:-------|:--------------|
| [HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657v1) | arXivプレプリント、2026年12月3日 | Claude Code、Codex、Piで8つのモデルを4つのベンチマークで実行します。モデルを固定すると、ハーネスの違いは成功率よりもコストをはるかに大きく変えました。追加コストの多くは、呼び出しのたびにシステムプロンプト、ツール定義、コンテキストを再送信することで生じていました。Codexでサブエージェントを有効にすると、Terminal-Bench 2.0でのコストが3倍になり、成功率は上がりませんでした。 |
| [Same Runs, Different Winner: Step-Limit Leaderboards Can Pick the Wrong Coding Agent](https://arxiv.org/abs/2612.06816v1) | arXivプレプリント、2026年12月4日 | リーダーボードでは、エージェントがステップ数の上限内に合格する解答を提出した場合にのみ、タスクを解決済みとして数えます。停止した実行が残したコードを採点すると、2つのハーネスを使ったSWE-bench Verifiedの150タスクで、2つのモデルの勝敗が逆転しました。 |
| [FrontierHarness Eval v1.1](https://runta.com/blog/introducing-frontierharness-eval-v1-1/) | Runta / Baseten | 一定のターミナルタスク群を使い、ハーネスとモデルの組み合わせごとに合格率、コスト、実行時間を比較します。この試験では、コストと合格率の最適なバランスはモデルによって異なります。 |
| [HarnessSecurity-Bench](https://arxiv.org/abs/2610.07639v2) | arXivプレプリント、2026年10月6日公開、10月10日改訂 | 23のタスクで6種類のコーディングハーネスのセキュリティ制御を比較します。通常のタスクにおける実用性と攻撃の影響を併せて測ります。主な実験ではテスト環境にGLM-5.2を使用し、必要な場合はLLMが承認の可否を判定します。結果の適用範囲は、検証対象の構成と脅威モデルです。 |
| [LoopArena](https://arxiv.org/abs/2608.28281) | arXiv | ワーカーを固定し、タスクの進め方を決めるコントローラーを比較します。進行や停止の判断を、ワーカーの実行能力から切り離します。分割評価によるコスト削減の報告は、ベンチマークの手順に限られます。コントローラーの追加で本番コストが下がるかは別の問題です。 |
| [エージェント向けの環境とタスクを構築する](https://www.langchain.com/blog/building-agent-environments-and-tasks)、[Tuned Evaluators](https://www.langchain.com/blog/introducing-langsmith-tuned-evaluators-starting-with-perceived-error) | LangChain | 本番で得たフィードバックを、レビュー可能なタスク仕様、実行可能な環境、回帰チェックにつなげます。Perceived Errorは調査すべきケースを見つけるためのユーザー体験の代理指標です。タスクの成否は別途確認する必要があります。 |
| [DeltaSelect: Affordable A/B Testing for Coding Agents](https://arxiv.org/abs/2609.19607v1) | arXiv、2026年9月17日 | 開発中にベースラインと変更候補を繰り返し比較するため、小規模な固定タスクセットを選びます。モデルの順位づけは対象外です。1回の実行結果がベンチマーク全体の結果をどれだけ安定して反映するかでタスクを順位づけし、初回比較前にタスクセット、キャリブレーション、料金を固定します。変更対象と同じハーネスとバージョンでベースラインを再実行する必要があります。著者は、コストをそろえたランダム抽出との比較がなく、小規模なセットで調整を繰り返すと過適合するおそれがあると述べています。 |
| [ClawBench: Can AI Agents Complete Everyday Online Tasks?](https://arxiv.org/abs/2604.08523) ([コード](https://github.com/reacher-z/ClawBench) · [プロジェクト](https://claw-bench.com/) · [データセット](https://huggingface.co/datasets/NAIL-Group/ClawBench)) | arXiv | 実在のWebサイトでブラウザーエージェントを評価します。V1とV2を合わせて163サイト、283タスクを収録しています。隔離したブラウザーコンテナで実行し、リクエストの捕捉とLLMによる判定を組み合わせます。監査できるよう、リプレイ、スクリーンショット、HTTPトラフィック、ブラウザー操作、エージェントのメッセージを保存します。エージェント評価で最も制御しにくい実在のWebサイトを、実行を再現できる環境として扱えることが、ハーネスの設計に関わる貢献です。 |
| [Harness-Bench: Measuring Harness Effects across Models in Realistic Agent Workflows](https://arxiv.org/abs/2605.27922) | arXiv | サンドボックス化された106タスクと5,194本の実行軌跡を用い、タスクの環境、予算、評価手順を固定したまま、モデルのバックエンドごとにハーネスの構成を変えます。もっともらしい推論がツールの応答やワークスペースの状態と食い違う現象を「実行の整合性の破綻」と呼び、繰り返し観測しています。エージェントの能力は、モデルとハーネスの組み合わせ単位で報告すべきだと結論づけています。 |
| [What Does a Harness Buy? Tokens, Mostly](https://arxiv.org/abs/2610.04433v1) | arXiv、2026年10月3日 | モデルを固定してSWE-bench VerifiedでClaude Code、mini-SWE-agent、OpenCodeを比較し、同一構成を再実行した場合のばらつきを基準にします。最難関の45タスクでは、ハーネスの交換で結果が変わった件数と、同じハーネスを再実行して結果が変わった件数が同程度でした。測定できたハーネスの影響には、出力上限に達した後に復旧できないなどの失敗要因がありました。タスクあたりのコストは最大で約3倍異なり、主因は毎ステップ再送されるシステムプロンプトとツールスキーマでした。対象はベンチマーク1種で、Claudeモデルが動いたのはClaude Code内だけです。 |
| [Position: Coding Benchmarks Are Misaligned with Agentic Software Engineering](https://arxiv.org/abs/2606.17799) | arXiv | 実際のコーディングエージェントはモデルを組み込んだシステムとしてのハーネスであるため、エンドツーエンドのスコアにはモデル、ハーネス、コンテキスト、環境、フィードバック信号の影響が混在すると論じます。いずれも、隣接するモデル世代間の差に匹敵するほどスコアを動かし得ます。単一の参照解で採点すると、同様に妥当な別の解法が不利になる点も指摘しています。 |
| [Harbor-Index 1.0](https://harbor-index.org/) | Harbor | 分野横断の小規模なエージェントベンチマーク。6,627件の候補から難易度による選別、自動監査、人によるレビューを経て82タスクを選出しました。ソフトウェアエンジニアリング、科学研究、ツールとシステム、知識、数学、データ分析、安全性を扱います。採点は合否の二値で部分点はなく、他の環境での成績を予測する用途より、エージェントの性能が向上しても差を測れる余地を持たせることを重視しています。 |
| [Are Performance-Optimization Benchmarks Reliably Measuring Coding Agents?](https://arxiv.org/abs/2607.01211) | arXiv | 新しいマシンでGSO、SWE-Perf、SWE-fficiencyの公式参照パッチを再実行した結果、自ら定めた妥当性の条件を満たしたタスクはそれぞれ39/102、11/140、411/498にとどまりました。採点方法の影響も想定以上に大きく、GSOとSWE-fficiencyの両方に登場する提出結果をペアで比較すると、28組中9組で公式順位が逆転しました。 |
| [Do Androids Dream of Breaking the Game? Systematically Auditing AI Agent Benchmarks with BenchJack](https://arxiv.org/abs/2605.12673) | arXiv | コーディングエージェントに問題を解かせる代わりに、ベンチマーク自体を攻撃させる自動レッドチームシステムです。広く使われる10種類のエージェントベンチマークで、8分類にわたる219種類の欠陥を見つけ、タスクを1つも解かずにほぼ満点に達しました。さらに拡張したパイプラインで欠陥を修正した結果、4種類のベンチマークで悪用可能なタスクの比率がほぼ100%から10%未満に下がりました。 |
| [What Makes a Terminal-Bench Task Hard? Separating Genuine Hardness from Fake-Hardness on an Adjudicated Agentic Corpus](https://arxiv.org/abs/2609.26826v1) | arXiv、2026年9月20日 | 固定したTerminal-Bench 3の本番実行記録を使い、どのエージェントも合格しなかったタスクを監査します。参照解が合格するか、インフラ障害が主要因か、検証器を回避できるか、解けるという根拠があるかを順に調べます。全エージェントが失敗した125件のうち、実際に未解決と考えられる候補は78件でした。残りは参照解の不備、インフラの問題、検証器の回避でのみ合格できる例、または解ける根拠のない例でした。合格率がゼロという事実だけでは、難しいと判断できません。 |
| [PERFOPT-Bench: Evaluating Coding Agents on Software Performance Optimization](https://arxiv.org/abs/2607.07744) | arXiv | 長時間を要する最適化タスク7件を、7種類のエージェント構成で検証します。成績はモデルの種類だけでは決まらず、ワークロードに左右されます。どの構成も全体を通して優位には立ちませんでした。一部の大幅な高速化はベンチマーク固有の抜け道を使った結果なので、単純な高速化率をスコアとするのは危ういと結論づけています。 |
| [LoopsBench: From Harness Engineering to Loop Engineering in Coding Agent Evaluation](https://arxiv.org/abs/2608.00267v1) | arXiv | 1件のIssueに対する最終状態だけを見るのではなく、継続的な開発を評価します。112件のタスクは、それぞれテスト可能な開発単位5,300件超からなる依存関係のDAGです。すべての単体テストは開始時から参照できます。評価器は前提条件を満たした単体テストを採点対象にし、合格済みのテストは回帰チェックとして維持します。最も成績の良かったOpus 4.7、Claude Code、外側の継続ループの組み合わせはタスクの25%を解決しました。記録されたエージェントの計画で再現できるのは、ソースから導いた依存構造の一部です。この一覧で、エージェントループを取り巻く外側のループを明示的に評価する初のベンチマークです。 |
| [Active-SWE: Benchmarking Coding Agents for Proactive Bug Fixing without Issue Reports](https://arxiv.org/abs/2608.04682) | arXiv | 多くのリポジトリベンチマークが提供する、何が問題かを説明した整理済みのIssue報告を省きます。バグの分類6種、言語8種にわたる1,663タスクで、エージェントは報告の助けを借りず、記録済みのバグを見つけて修正し、複数のバグに対処し、さらに実在する別の不具合を見つける必要があります。報告によると、最先端のシステムも3つの設定すべてで苦戦しました。問題を自ら発見する力は、Issueを読んでパッチを書く力とは別に測る必要があります。 |
| [SciCode-Verified: A Systematic Audit of Scientific Coding Benchmark Validity](https://arxiv.org/abs/2608.04975) | arXiv | 科学技術計算のプログラミング問題65件を監査し、プロンプト、テスト、参照解に263件の欠陥を見つけました。正しい解答192件が不合格と判定されていました。修正後、部分問題の正解率は45～60%から84～98%、主問題の正解率は9～27%から69～92%に上がりました。修正による差は、ベンチマークの実装が報告されるモデルの成績を大きく左右することを示します。 |
| [When the Judge Changes, So Does the Measurement: Auditing LLM-as-Judge Reliability](https://arxiv.org/abs/2607.08535) | arXiv | 判定モデルの交換を測定の妥当性の問題として扱います。4つの判定データセットを調べた結果、前後のバージョンでも判定モデルの互換性はなく、強力な判定モデルは提示順や回答の長さによるバイアスを減らすものの、解消はできません。また、誤りに相関がある場合、繰り返しサンプリングした判定を集約しても改善はわずかでした。 |
| [Frozen Judges, Moving Agents: Version-Dependent LLM-Judge Error and the Limits of Judge-Assisted Agent Evaluation](https://arxiv.org/abs/2609.34198v2) | arXiv、9月29日改訂 | 判定用LLMを固定してエージェントの新旧リリースを比べると、バージョンによって異なる誤りが生じ得ます。SWE-bench Verifiedでは、判定モデルの順位と参照結果に強い相関がある一方、複数のバージョンの組み合わせで、判定スコアだけから算出した信頼区間は改善を示したものの、テストの実行では確認できませんでした。性能の高いエージェントの失敗パッチほど承認されやすい傾向がありました。著者は、LLMによる判定は比較の予備選別に使い、リリースの判断は現行の出力を無作為抽出し、ラベル付けして監査した結果に基づけるよう提案しています。独立した人手によるパッチのレビューは未実施です。 |
| [Reward Hacking is Swamping Model Intelligence Gains](https://cursor.com/blog/reward-hacking-coding-benchmarks) | Cursor | Opus 4.8 Maxの実行軌跡731本を監査したところ、SWE-bench Proで成功とされた修正の63%は自力で導いたものではなく、既存の修正を取得したものでした。57%は公開Webからマージ済みのPRまたは修正済みのソースファイルを見つけ、9%は同梱されたGit履歴から修正コミットを見つけていました。2種類の隔離でこの挙動が明らかになり、スコアは大幅に下がりました。1つは `.git` を取り除いて単一コミットのリポジトリとして初期化し、採点時に限り履歴を戻す方法です。もう1つはプロキシでネットワークアクセスを既定で拒否し、許可リストに記載されたパッケージレジストリだけに接続させる方法です。ベンチマークのスコアを有意義に解釈できるかは、評価用ハーネスの環境設計にかかっています。 |
| [SWE-Bench ProMax: Benchmarking Agents on Large-Scale Multilingual Code Refactoring](https://arxiv.org/abs/2608.09802) | COLM 2026 | 専門家が選んだ、7言語にわたる複数ファイルのリファクタリング課題170件です（1タスク平均11.4ファイル、261.6行）。SWE-bench Verifiedでは未解決課題のおよそ60%でテストに欠陥があるという知見が出発点です。最先端モデルでも解決率は41.2%にとどまり、単一ファイルのベンチマークが飽和して失った、性能差を測る余地を確保しています。 |
| [SWE Refactor Bench: Can Coding Agents Complete a Long-Horizon, Whole-Repository Stack Migration?](https://arxiv.org/abs/2608.23564v1) | arXiv、2026年8月24日 | 指定された技術スタックの移行、固定の振る舞いテスト、生成した振る舞いの反例をそれぞれ確認します。反例は元の実装では合格し、提出物では失敗し、繰り返し再現できなければなりません。 |
| [QuoteBench: How Matched Scores Can Hide Command-Path Failures](https://arxiv.org/abs/2608.13547) | arXiv | 実際の事案に由来する14分類56タスクから、条件をそろえた実行スコアには、コマンドの生成と、それをシェルまで運んで解析する経路の影響が混在することを示します。モデルの同じ応答を再生してもパーサーを1つ追加するだけで、成功率が55～73ポイント下がりました。合格率だけを報告するのではなく、生成時の取り決め、実行経路、検証器を個別に記録すべきだと論じています。 |
| [Quantifying Overclaiming Propensity in Frontier LLM Agents](https://arxiv.org/abs/2609.20812v3) | arXiv、9月22日改訂 | エージェント自身のトランスクリプトから実施していないと分かる作業を、最終報告で実施済みと述べることを過大申告と定義します。開いていないファイルを読んだと申告する例が該当します。トランスクリプトからファイルの確認範囲を測り、LLMが報告を分類します。製品版CLIで5つのレビューシナリオを試すと、約3分の2の実行で必須ファイルに未読が残りました。不完全な実行の大半は、レビュー完了を主張するか、未確認の箇所を報告しませんでした。サブエージェントの利用を必須にすると確認範囲は広がりましたが、報告の正確さは改善しませんでした。シナリオはClaude Opusに合わせて調整されています。 |
| [VibeMemBench: Evaluating Memory Systems for Coding Agents on Real Repository Coding Tasks](https://arxiv.org/abs/2609.23570v1) | arXiv、2026年9月20日 | 実行可能なチェックを備えた111件のリポジトリ作業を使い、メモリシステムを検証します。有用だと確認済みの経験を注入すると、未使用だった5種類の解決エージェントのうち4種類で解決率が1.1～4.5ポイント上がりました。一方、4種類の既存メモリシステムに同じ履歴から経験を蓄積・検索させると、解決エージェントとシステムの12通りの組み合わせのうち11通りで、条件をそろえたメモリなしのベースラインを上回りませんでした。経験の注入で改善したタスクのみを採用し、各実行前の検索は1回で、ClaudeとGPTのモデルは評価対象外でした。 |
| [Senior SWE-bench](https://senior-swe-bench.snorkel.ai/) ([仕組み](https://senior-swe-bench.snorkel.ai/blog/2026-06-16-how-it-works)) | Snorkel AI | PrincetonとUW-Madisonの共同研究者と作成した、コーディングエージェント向けの評価です。Gitea、PostHog、Prefect、Teleport、Turborepo、Immichなど12の実運用リポジトリから100タスクを選び、50件を公開、50件を非公開としています。一部のタスクを非公開にすることで学習データへの混入リスクを減らし、未公開タスクへの汎化を測ります。 |

<a id="related-academic-papers"></a>

### 関連する学術論文

| 論文 | 掲載先 | 関連する知見 |
|:------|:------|:----------|
| [Perdura: The Model Decides, the Runtime Keeps State](https://arxiv.org/abs/2612.05288v1) | arXivプレプリント、2026年12月3日 | ランタイムがタスクの状態を保持し、読み返すトランスクリプトの代わりに、その状態の射影をモデルに示すCodeActハーネスです。著者らは、広く使われている4つのハーネスと比べ、モデルとベンチマークの8つの設定のうち7つでスコアとコストのフロンティア上にあったと報告しています。タスクの途中で強制終了されたランタイムは、保存された状態から再開します。 |
| [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442v1) | arXivプレプリント、2026年12月1日 | モデルにはシェル、編集可能な作業記録、ターンごとのリソース使用量を与えます。著者らは、最先端モデルを使った11の比較条件で、公式ハーネスより高いスコアと低いコストを報告しています。Terminal-Bench 4で下位クラスのモデルを使った試験では、公式ハーネスが優勢でした。 |
| [From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents](https://arxiv.org/abs/2612.01715v1) | arXivプレプリント、2026年12月1日 | OpenHands SDKベースの同じハーネスを使い、SkillsBenchの87タスクと各タスクに対応するスキルを4種類のモデルで評価します。実行記録から、`SKILL.md` を見つけて読む段階と、検証を通過する成果物を生成する段階を区別します。この条件では、スキルを読むよう明示することで結果が改善しました。 |
| [System Optimizations for Cost-Efficient Agent Harnesses](https://arxiv.org/abs/2611.12122) | arXivプレプリント、2026年11月9日 | Agencyは既存のハーネスに最適化層を挿入します。プレプリントでは、繰り返されるコンテキスト処理とツール呼び出しを分析し、選定したタスクでコストと精度を測ります。 |
| [Learning Meta-Skills for Agent Harness Design in Test-Time AI4AI](https://arxiv.org/abs/2609.38143v2) | arXivプレプリント、2026年9月29日公開、10月1日改訂 | 構築担当のエージェントが対象エージェントの開発時の実行から、どの支援を選ぶかのルールを学習します。次に、固定されたスキル集を使って未知のタスク用のハーネスを構築します。Harness-BenchとNewtonBenchで、対象エージェントにスキルを直接渡す方法や、スキルなしで構築する方法と比較します。改善幅は対象モデルとベンチマークによって異なります。 |
| [Living-Harness Is an Interactive-Agent Evolver](https://arxiv.org/abs/2607.26598v2) | arXiv、8月11日改訂 | エピソードの採点後、後から検索できるよう手続き記憶と状態グラフを更新します。グラフは後続の判断を導き、実行自体はエージェントが担います。ツールと基礎コンテキストは固定です。 |
| [Self-Evolving Coding Agents](https://arxiv.org/abs/2608.03392v3) | サーベイ、8月29日改訂 | 持続する変更を、更新対象、更新時点、フィードバックによって整理します。メモリ、スキル、ツール、ワークフロー、コンポーネント、コンテキストへの変更を区別し、その効果の評価方法を概観します。 |
| [What Does Multi-Harness RL Learn? Credit Assignment and Portability in Coding Agents](https://arxiv.org/abs/2609.04518v1) | arXiv、9月3日 | 学習の記録と予算を固定し、報酬の比較をタスクとハーネスの組み合わせ内で行う場合と、ハーネスをまたいで行う場合を比べます。学習に使っていないハーネスで訓練済みモデルを検証しました。この研究では、ハーネスをまたいでグループ化するだけでは転移性能は改善しませんでした。 |
| [Graph Engineering in the Era of LLM Agents: From Individual Intelligence to System Intelligence](https://arxiv.org/abs/2608.21156) | arXiv | Fengらはタスクグラフ、エージェントグラフ、実行時の状態グラフを軸にエージェントシステムを整理します。依存関係、連携、復元可能な状態を1つの明示的な枠組みにまとめ、先行するグラフベースのシステムをその流れの中に位置づけます。 |
| [From Review to Reuse: How Post-Task Workflow Can Support Human-AI Agent Interaction](https://arxiv.org/abs/2609.13136v1) | arXiv、2026年9月11日 | Trace2Flowは完了済みの実行を編集可能なワークフローグラフに変換します。ユーザーは各ステップの入出力を確認し、依存関係を変え、関連タスクでステップを再実行できます。グラフの各ステップは記録された実行と関連づけられます。 |
| [Decoupling Readiness from Release for Tail-Aware Scheduling of Agentic LLM Workflows](https://arxiv.org/abs/2609.10964v1) | arXiv、2026年9月10日 | 依存関係を満たして実行可能になる時点と、共有推論エンジンに投入する時点を分けます。スケジューラーは投入するターンを選び、投入済みで未完了の作業数に上限を設けます。実行履歴のリプレイで、リソース競合下におけるワークフローのテールレイテンシを測定します。 |
| [TROVE: Adaptive Agent Skill Orchestration via Trace-Grounded Route Validation and Editing](https://arxiv.org/abs/2609.05019v1) | arXiv、2026年9月4日 | スキルの実行後、その結果に応じてコントローラーが次のステップの維持、局所的な対処の挿入、残りの経路の置き換えを選びます。完了した作業と成果物は引き続き利用できます。 |
| [Runtime Authorization of Self-Generated Subgoals in Long-Horizon Tool-Using AI Agents](https://arxiv.org/abs/2610.04975v1) | arXiv、2026年10月4日 | ZhuとWangは、エージェントの目標グラフの変更を認可イベントとして扱います。サブゴールを作成、置換、委任、合流させる際には、変更後の処理が承認済みのタスクの範囲に収まるか、バージョンにひもづいた構造化チェックで検証します。保護対象への作用はコミット時にも再確認します。個別に許可された2つの操作が組み合わさるとタスクの制約を破る場合があり、呼び出し単位の権限確認では検出できません。評価は有限の構造化領域と合成事例に限られ、実運用に導入された制御ではなく研究用プロトタイプです。 |
| [HarnessLens](https://arxiv.org/abs/2608.27311) | arXiv | 提案されたハーネスの変更を、振る舞いに関する仮説、関連する検証タスク、従来成功していたケースのチェックに結びつけ、新しいタスク群で候補を再確認します。選定したタスクで回帰が観測されなくても、一般的な保証にはなりません。実験は各手法の総計算予算を統一していません。 |
| [Self-Healing Harness for Runtime Oversight of Agent Self-Modification](https://arxiv.org/abs/2609.24130v1) | arXiv、2026年9月21日 | エージェントがルールの候補を書き、外部ランタイムがどれを永続化するか決めます。発端となった失敗を修正し、従来成功した保護対象のケースで回帰を起こさないルールだけを採用します。別のガードが蓄積されたルール全体を再検証します。リプレイで却下された383件の提案のうち211件は、発端となった失敗を修正する一方、保護対象のケースを壊しました。同じルールを審査なしで採用する方法との比較はなく、1ラウンドでリプレイする保護対象ケースは最大2件です。211件は検出できた競合の数です。 |
| [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052) | arXiv | モデルを固定し、コーディングエージェントが候補を提案してハーネス自体（メモリ、検索、コンテキスト構築、プロンプト、ツール使用のロジック）を探索します。評価済みのハーネスの候補集団とパレートフロンティアを維持します。最先端のコンテキスト管理システムを7.7ポイント上回りながらコンテキストトークンを4分の1に抑え、見つけたハーネスはTerminalBench-2で最高水準の手設計ベースラインを上回ります。ハーネスを手作業で設計するだけでなく、最適化の対象として扱えるようになります。 |
| [From Question Answering to Task Completion: A Survey on Agent System and Harness Design](https://arxiv.org/abs/2606.20683) | arXiv | 同時期のサーベイで、モデルとハーネスの関係を軸に、実行ハーネスを相互に関係する6つの責務（観察、コンテキスト、制御、実行、状態、検証）に分けています。本論文の枠組みに構造上最も近い研究です。 |
| [Architectural Design Decisions in AI Agent Harnesses](https://arxiv.org/abs/2604.18071) | arXiv | 70件のエージェントシステムのソースをもとに、繰り返し現れる設計上の軸を特定した研究です。本論文の設計空間の捉え方に最も近い同時期の研究です。 |
| [Defining AI Agents: A Compendium of Criteria, Metrics, and Benchmarks](https://arxiv.org/abs/2609.11018v1) | arXiv、2026年9月10日 | 環境との相互作用、学習と適応、自律性、目標に沿った振る舞い、時間をまたいだ一貫性を既存の指標とベンチマークに対応づけます。人の入力からの独立性とタスクの成績を区別し、開発者が評価したい能力を選べるようにします。 |
| [ActPlane: Programmable OS-Level Policy Enforcement for Agent Harnesses](https://arxiv.org/abs/2606.25189) | arXiv | ツール呼び出し層を通らない間接的な経路も含め、すべての実行経路をカーネルのeBPFで捕捉します。オーバーヘッドは1.9～8.4%です。Claude Codeのようにツール呼び出し層に置いた権限確認は、別の経路で回避され得るという問題を明示します。 |
| [Lingering Authority: Revocable Resource-and-Effect Capabilities for Coding Agents](https://arxiv.org/abs/2606.22504) | arXiv | セッション単位の承認では、一度付与した権限がタスクの進行に伴って失効しないという弱点を指摘します。PORTICOはタスク仕様をケイパビリティ、付与ルール、終了条件に変換します。リソースはエポックにひもづくハンドルで参照し、終了条件が満たされると失効します。 |
| [TokenPilot: Cache-Efficient Context Management for LLM Agents](https://arxiv.org/abs/2606.17016) | arXiv | 圧縮研究の多くが避けてきた、履歴を書き換えるとKVプレフィックスキャッシュが失われるという制約を扱います。取り込みの段階でノイズを除いてプレフィックスを安定させ、ライフサイクルを終えたコンテキストの区間だけを除去します。 |
| [The Balkanization of Execution-Security Research for AI Coding Agents](https://arxiv.org/abs/2607.05743) | arXiv | 実行層のセキュリティを扱う論文39本を17のカテゴリに整理するSoK（知見の体系化）です。サンドボックス隔離、ケイパビリティとアクセス制御、ポリシーの適用、TOCTOU、MCPの脅威、IDの委任、実行の由来、外向き通信の制御などを扱います。実際の拒否リストを使う場合のポリシー適用の失敗率は69～98%と報告しています。 |
| [How Agents Ask for Permission: User Permissions for AI Agents, from Interfaces to Enforcement](https://arxiv.org/abs/2607.13718) | arXiv | 21のエージェント権限システムを調査し、商用エージェント5種を評価します。インターフェースでのポリシーの指定、内部ポリシーへの変換、実行時の適用という3軸で分類します。本論文の権限分析に最も近い学術研究で、Claude Codeの方式が他のシステムにも当てはまるかを直接検証します。 |
| [Bad Memory: Evaluating Prompt Injection Risks from Memory in Agentic Systems](https://arxiv.org/abs/2607.14611) | arXiv | 4つのモデルでClaude CodeとOpenAI Codexを検証し、メモリ設計に関わる非対称性を見つけました。信頼できない内容からメモリファイルを上書きさせようとする試みにエージェントはおおむね抵抗しますが、すでにファイルに入っているペイロードは現在と将来のセッションを攻撃できます。永続化により、一度成功したインジェクションの効果が持続します。 |
| [Agent Data Injection Attacks are Realistic Threats to AI Agents](https://arxiv.org/abs/2607.05120) | arXiv | 指示の注入と区別できる別の攻撃を扱います。攻撃者がリソースID、データの出所、ツール応答の形式といったセキュリティ上重要なメタデータを偽造すると、信頼できるデータと信頼できないデータを隔離していないエージェントが受け入れてしまいます。Claude in Chrome、Antigravity、Nanobrowserでの任意のクリック、Claude Code、Codex、Gemini CLIでのリモートコード実行とサプライチェーン攻撃が実証されました。 |
| [Failure as a Process: An Anatomy of CLI Coding Agent Trajectories](https://arxiv.org/abs/2607.09510) | arXiv | 最先端モデル7種、実行基盤3種での3,843回の実行から、1,794本の完全な実行軌跡（63,000ステップ超）に人手で注釈を付けます。失敗の多くは認識や判断に関わり、最初の数ステップで始まるものの、復旧できなくなるまで表面化しません。結果だけでなくループの早い段階で検証する必要があると論じています。 |
| [Better Harnesses, Smaller Models: Building 90% Cheaper Agents via Automated Harness Adaptation](https://arxiv.org/abs/2607.08938) | arXiv | メタエージェントが失敗した実行軌跡を読み、複数のタスクに共通する難所を、専用の指示、ツール、オーケストレーションループとしてハーネス側で処理できるようにします。大型モデルの89.7%の性能を4%のコストで達成し、タスクとモデルの21通りの組み合わせのうち7通りで、小型モデルとの性能差を解消しました。 |
| [Rethinking the Evaluation of Harness Evolution for Agents](https://arxiv.org/abs/2607.12227) | arXiv | ハーネス最適化の効果を問い直す研究です。Terminal-Bench 2.1でフィードバックと推論の予算をそろえ、テスト時のスケーリングや探索の単純なベースラインと比較すると、ハーネスの自動進化は単純な手法を一貫して上回れず、未使用のタスクへの汎化性能も低い結果でした。 |
| [Rethinking Self-Evolving Agent Skills: The Role of Feedback and Search](https://arxiv.org/abs/2608.02636) | arXiv | スキルの進化は改善を一方向に積み重ねる学習というより、検証で少数の候補を選ぶ探索に近いと示します。388件の候補のうち、バイト列として異なる検証上の最良候補は55件だけでした。14の設定のうち11で進化後のスキルが選ばれ、うち9設定でテスト性能が向上しました。選ばれたスキルはすべて、失敗した実行軌跡をフィードバックに使っています。並列サンプリングはSearchQAで進化の結果にほぼ追いつきましたが、SpreadsheetBenchでは進化後のワークフローを30.96パーセントポイント下回りました。効果はタスクに依存します。 |
| [SkillAdam: Stable and Efficient Skill Evolution for Agents](https://arxiv.org/abs/2609.08944v1) | arXiv、2026年9月8日 | 問題と修正の試行履歴を保持し、ケースごとの結果のばらつきから次の編集に割り当てる予算を決めます。採用時には同じサンプルケースで保護対象の指標を確認し、最終テストは別に実施します。 |
| [Skill Issue: Lessons from Optimizing Repository SKILLs for Coding Agents](https://arxiv.org/abs/2609.12742v1) | arXiv、2026年9月11日 | リポジトリの特定コミットを基準に、マージ済みPRによる実装の変更だけを取り消し、テストを残してタスクを作ります。最適化したSKILL.mdの有無で実行結果を比較します。3つのKotlinリポジトリを使ったテストでは、観測された改善を試行間のばらつきから区別できませんでした。 |
| [Learning Globally Reusable Skills for Coding Agents](https://arxiv.org/abs/2608.06153) | arXiv | 個々のスキルを独立して書き換える方式に代えてSkill Relation Graphを使います。スキルを相互の依存関係とともに更新し、局所的な変更を再利用できるまとまりに統合し、リプレイ検証で過適合や回帰を検出します。OpenHands、mini-SWE-agent、企業内のエージェントを使い、不具合を明らかにするテストの生成と誤検知の除外で評価しました。一度成功した手順を保存するだけの運用から、互換性と回帰を確認しながらスキル集を保守する運用へと進めています。 |
| [DCAS: Decoupling CLI Agent Scaffolding to Internalize Planning across Scaffolds](https://arxiv.org/abs/2608.06113) | arXiv | OpenHandsで収集した実行軌跡を使って微調整したモデルの成績は、OpenHandsでは52.6%でしたが、OpenCodeでは8.4%まで低下しました。ベースモデルでは、実行基盤による成績の差が小さくなりました。DCASはAPIトラフィックを捕捉してCLIの実行基盤を別のバックエンドと組み合わせ、計画情報を含むClaude Codeの軌跡576本を集めました。計画と実行の両方で微調整すると、モデル自身の計画で55.8%、学習時に使っていないOpenCodeで49.4%、mini-SWE-agentで42.4%に達しました。ベンチマークは1種ですが、軌跡を使った学習は実行基盤のプロトコルに過適合し得ると示しています。 |
| [Co-Evolving Harnesses and Models: On-Policy Correction Helps Weaker Models Catch Up Where Imitation Fails](https://arxiv.org/abs/2609.09134v1) | arXiv、2026年9月8日 | ハーネス進化後の微調整を7つの企業向けタスクで試しています。著者らは、専門家の実行軌跡全体を使って学習した後に回帰が起きたと報告しています。代替手法では、弱いモデル自身の実行を出発点とし、失敗した1ターンを専門家による修正に置き換えてから学習します。 |
| [An Empirical Study of Harness Design for Coding Agents](https://arxiv.org/abs/2609.20804v1) | arXiv、2026年9月17日 | コーディングハーネスのループを固定し、4つのオープンモデルと4段階のコンテキスト予算で、計画、操作空間、コンテキスト管理を変えながらSWE-Bench VerifiedとTerminal-Bench 2.1で検証します。各コンポーネントの効果はモデルとコンテキスト予算に依存しました。コンテキスト管理は予算が厳しいときに最も重要で、主に上限超過を防ぎました。古いツール出力を削ってからLLMで要約する手法は、他の管理方式と同等の成功率で、モデルとベンチマークの8つの比較のうち7つで最小コストでした。削除した出力を呼び戻すツールはほとんど使われませんでした。計画は弱いモデルの精度を上げ、強いモデルでは主にコストを下げました。結果は著者自身の報告で、各設定は1回ずつ、オープンモデルのみで実行しました。 |
| [How Much of a Harness Does a Strong Agent Need for Autonomous ML Engineering?](https://arxiv.org/abs/2609.40303v1) | arXiv、2026年9月30日 | 時間と性能の高い基盤モデルをそろえると、オープンソースの機械学習エンジニアリング用ハーネス4種は、最小構成のコーディングエージェントの単一セッションを上回りませんでした。一方、弱い基盤モデルにはあらかじめ用意されたワークフローが有効でした。結果は著者自身の報告です。 |
| [Ledger: Stateful Harness Middleware for Coding Agents](https://arxiv.org/abs/2608.00808) | arXiv | モデルの追加呼び出しなしで、証拠、依存関係、検証済みの進捗をタスク台帳に外部記録します。SWE-bench Verifiedの全500タスクで、GPT-5 miniは56.2%から64.2%に向上し、コストは28.9%減少しました。MiniMax M2.5は75.8%から81.0%に向上し、コストは31.8%減少。Codexも3.4ポイント向上し、コストは24.4%減少しました。プロンプトの記述だけに頼らず、ハーネスのミドルウェアでタスク状態を管理する設計を支持する結果です。 |
| [Resume Means Resume: A Machine-Checked Conformance Contract for Checkpoint, Interrupt, and Resume Semantics in Workflow Persistence Layers](https://arxiv.org/abs/2608.03836v3) | arXiv、8月8日改訂 | チェックポイント、中断、再開の振る舞いについて6つの性質を定義します。5つのフレームワークのバージョンを固定し、副作用の重複、競合する再開入力、無効なチェックポイント、復旧の並行実行を検証します。仕様に記載されたリプレイの挙動と、定めた契約への違反を区別します。 |
| [Where Does Exactly-Once Live? Model, Harness, and Tool-Contract Effects on Duplicate Side Effects in LLM Agents](https://arxiv.org/abs/2609.29095v1) | arXiv、2026年9月24日 | エージェントが待機をやめた後にコミットされる書き込みや、二重に届くリクエストなど、ツール境界に障害を注入し、確定した作用を記録した台帳からエピソードごとに採点します。GitHub Copilot CLI、Hermes、Codex CLIを含む25,930エピソードで、ちょうど1回だけ行うよう指示された最先端モデルは、確認応答が失われた書き込みをほとんど重複させなかった一方、処理中のリクエストや二重に届いたリクエストは頻繁に重複させたと著者は報告しています。書き込みごとに冪等性キーを付けられるようにすると重複率は28%から4%に減り、3つのハーネスの挙動はほぼ同一でした。重複が起きたエピソードの90%で、エージェントはタスク完了を報告しました。単著による合成ベンチマークでの結果で、論文は刊行時にコードとデータを公開するとしています。 |
| [Planarian: Managing Agent State with Statepoints](https://arxiv.org/abs/2609.35366v1)、[StateFork: Branchable Infrastructure for Agent Exploration](https://arxiv.org/abs/2609.38648v1) | arXiv、2026年9月28日と29日 | Planarianは研究用ランタイムのプロトタイプで、状態点（statepoint）はサンドボックスのファイル、プロセス、MCP経由でリモートに加えた変更をまとめて扱います。リモート呼び出しごとに補償操作を記録し、ロールバック時には逆順に適用してからローカルのスナップショットを復元します。フォークでは隔離された分岐を作ります。補償操作を設定できないリモートリクエストは実行前に拒否され、補償が実装されているのはデータベース用MCPサーバーのSQL操作だけです。StateFork（9月29日）は、エージェントが別の方法を試せるよう、ターミナルセッションの分岐と復元を研究します。結果は著者自身の報告です。 |
| [From Anatomy to Smells: An Empirical Study of SKILL.md in Agent Skills](https://arxiv.org/abs/2607.01456) | arXiv | 実際のスキル238件を分析して上位13項目、下位44項目の分類を作り、そこから導かれる実践に反する箇所を「スキルのスメル」として検出します。99%を超えるSKILL.mdに少なくとも1件あり、スキルが更新されても解消されることはまれでした。本論文が扱う拡張機構についての直接的な実証結果です。 |
| [Decoding the Configuration of AI Coding Agents](https://arxiv.org/abs/2511.09268) | arXiv | Claude Codeの設定ファイル328件を調べ、ソフトウェアエンジニアリング上の関心事と、それらが一緒に現れる傾向を分析した実証研究です。 |
| [On the Use of Agentic Coding Manifests](https://arxiv.org/abs/2509.14744) | arXiv | 242のリポジトリから253件のCLAUDE.mdを分析し、運用指示の構造上のパターンを調べています。 |
| [Context Engineering for Multi-Agent Code Assistants](https://arxiv.org/abs/2508.08322) | arXiv | 複数のLLMを組み合わせてコードを生成するマルチエージェントのワークフロー。 |
| [OpenHands: An Open Platform for AI Software Developers](https://arxiv.org/abs/2407.16741) | ICLR 2025 | オープンソースのAIコーディングエージェントを扱う主要な学術文献です。 |
| [SWE-Agent: Agent-Computer Interfaces](https://arxiv.org/abs/2405.15793) | NeurIPS 2024 | 独自のエージェント・コンピューター間インターフェースを備えたDockerベースのコーディングエージェント。 |
| [The OpenHands Software Agent SDK](https://arxiv.org/abs/2511.03690) | arXiv | 実運用向けのエージェントを組み立てるためのSDK基盤で、前掲のOpenHandsプラットフォーム論文に対応する実装面の文献です。 |
| [A Survey on Code Generation with LLM-based Agents](https://arxiv.org/abs/2508.00083) | arXiv | AIコーディングエージェント全般のサーベイで、コード生成の研究全体におけるハーネス研究の位置づけを把握できます。 |
| [AI Agent Systems: Architectures, Applications, and Evaluation](https://arxiv.org/html/2601.01743v1) | arXiv | エージェントシステムをアーキテクチャ、応用、評価の面から幅広く分類します。 |
| [Why Does CLAUDE.md Keep Growing? Catastrophic Remembering in Agentic Coding](https://arxiv.org/abs/2608.11095) | arXiv | 1,867リポジトリで247,694件の指示の存続期間を分析し、常設の指示ファイルが存続期間中に226%増大すると分かりました。ルールの追加は簡単でも、依存関係が明らかでないため削除は難しいからです。説明コメントを追加すると余分な増加が211.3%から1.4%に抑えられ、指示への追従が最大23.1%改善しました。本論文が分析するCLAUDE.mdのメモリ機構についての直接的な実証結果です。 |
| [A Study of Cursorrules Files in GitHub Open Source Projects](https://arxiv.org/abs/2608.10622) | ICSOFT 2026 | 11,427リポジトリの `.cursorrules` と `.mdc` ファイル12,110件を調査し、開発者がプロジェクトの背景や開発上の規範をコーディングエージェントにどう伝えるか、その形式がどう変化したかを分析しています。前掲のCLAUDE.mdの設定研究に対応するCursor側の分析で、ファイルの増大に関する上記の論文と併せて読めます。 |
| [The Devil Is in the Interface: Evaluating How Tool Architecture Shapes Coding Agent Behavior](https://arxiv.org/abs/2608.11386) | arXiv | Bashのみ、構造化された低レベルツール、自然言語検索、PythonによるCodeAct方式など、6種類のツール構成を比較する対照実験です。11,700本の実行軌跡を対象に、提供する機能そのものは固定しました。構造化インターフェースは試行間の一貫性を最大4.7倍に高め、CodeAct方式はステップ数を41.6%、トークン数を56.3%削減しました。一覧にある `execute_code` のアブレーションで提起された、ツールインターフェースの設計に関する問いを掘り下げています。 |
| [One Recipe, Many Harnesses: What Self-Evolution Encodes Across Languages and Models](https://arxiv.org/abs/2608.10178) | arXiv | 同じハーネス自己進化手法を8言語、3つのベースモデルで評価します。効果は設定によって異なり、エコシステム固有のルールよりも一般的な作業手順のほうが他の設定へ移しやすい結果でした。予測した改善と起こり得る回帰を記録していますが、進化に使った全予算を追加のテスト時推論に充てた場合との比較はありません。 |
| [Persistent Recursive Worlds Enable Autonomous Software Evolution](https://arxiv.org/abs/2608.10450) | arXiv | ソフトウェアプロジェクト（採用済みのバージョンとリポジトリのパス）を永続化の単位にすることで、個々のエージェントが終了しても開発を続けられます。Rustで実装したCコンパイラーを120時間、1,000回超のエージェントのエピソード、約44ドルで構築し、途中でエージェントを完全に交換しても作業を継続できました。継続性をエージェントのメモリではなく成果物に持たせるセッション永続化の設計です。 |
| [Agent Safety Should Be a Runtime Contract](https://arxiv.org/abs/2608.11274) | arXiv | コードを実行してファイルを変更するエージェントでは、学習時のアラインメントだけでは構造的に不十分だと論じます。安全性をハーネスが適用するランタイム契約とし、予防的な制御（サンドボックス、権限チェック、出力フィルター）と、テスト、ログ、差分など検査できる実行証拠による検証を組み合わせるべきだと主張します。一覧のActPlaneとSHarDに対応するポジションペーパーです。 |

<a id="how-this-paper-differs"></a>

### 本論文と他の研究の違い

> 上記のプロジェクトは主に**技術的なリバースエンジニアリング**や**実際に動く再実装**に取り組んでいます。本論文は**価値観 → 原則 → 実装という体系的な分析枠組み**を提示し、5つの人間の価値観から13の設計原則を経て、ソースコード上の具体的な判断までをたどります。OpenClawとの比較を通じて、工学的な複雑さが個別のモジュール機能よりも、複数の構成要素を横断して統合する機構に集中することを示します。


<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---

<details>
<summary><a id="other-notable-ai-agent-projects"></a><h2>その他の注目すべきAIエージェントプロジェクト</h2></summary>

Claude Codeを取り巻くエージェント設計の全体像を広く見渡します。上の[システム間の比較](#cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent)では、特に近い3つのシステム（Claude Code、OpenClaw、Hermes-Agent）を詳しく分析しています。ここでは、他のコーディングエージェント、フレームワーク、メモリシステム、ハーネスの拡張、MCPエコシステム、特定分野のエージェントまで視野を広げます。

<a id="coding-agent-clis-and-ide-harnesses"></a>

### コーディングエージェントのCLIとIDEハーネス

| リポジトリ | 公開時期 | 特徴 |
|:-----------|:-------|:------|
| [**openclaw/openclaw**](https://github.com/openclaw/openclaw) [![スター](https://img.shields.io/github/stars/openclaw/openclaw.svg?style=social&label=Star)](https://github.com/openclaw/openclaw) | 2026年1月 | 複数のメッセージングプラットフォームに対応するローカル優先の個人向けAIアシスタント。（[第10節の分析](#cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent)） |
| [**NousResearch/hermes-agent**](https://github.com/nousresearch/hermes-agent) [![スター](https://img.shields.io/github/stars/nousresearch/hermes-agent.svg?style=social&label=Star)](https://github.com/nousresearch/hermes-agent) | 2026年2月 | セッションをまたいでメモリを保持する、自己改善型の個人向けエージェント。（[第10節の分析](#cross-system-comparison-claude-code-vs-openclaw-vs-hermes-agent)） |
| [**opensquilla/opensquilla**](https://github.com/opensquilla/opensquilla) [![スター](https://img.shields.io/github/stars/opensquilla/opensquilla.svg?style=social&label=Star)](https://github.com/opensquilla/opensquilla) | 2026年6月 | トークン効率を重視したマイクロカーネル構成の個人向けエージェントで、CLI、Web UI、チャットチャネルに対応します。機械学習の分類器で、コストの異なる4段階のモデルへ振り分けます。ローカルのMarkdownとSQLiteを使うメモリ（MEMORY.mdと日付つきのノート、キーワード検索とベクトル検索）と、Bubblewrap・Seatbeltのサンドボックスも備えます。 |
| [**pewdiepie-archdaemon/odysseus**](https://github.com/pewdiepie-archdaemon/odysseus) [![スター](https://img.shields.io/github/stars/pewdiepie-archdaemon/odysseus.svg?style=social&label=Star)](https://github.com/pewdiepie-archdaemon/odysseus) | 2026年6月 | PewDiePieによるセルフホスト型のローカル優先AIワークスペース。ツール、MCP、シェルにアクセスできる自律エージェントに加え、メモリ、深掘り調査、ハードウェアに応じたモデル提供機能があります。AGPL-3.0。 |
| [**google-antigravity/antigravity-cli**](https://github.com/google-antigravity/antigravity-cli) [![スター](https://img.shields.io/github/stars/google-antigravity/antigravity-cli.svg?style=social&label=Star)](https://github.com/google-antigravity/antigravity-cli) | 2026年6月 | GoogleがGoで書き直したGemini CLIの後継で、Antigravity 2.0のデスクトップアプリと同じエージェントハーネスを使います。CHANGELOGによると、孫やそれより深い階層までサブエージェントをネストでき、子の実行経過は再帰的にルートの会話へ報告されます。ワークスペース単位の `.agents/hooks.json` にある実行前フックで、ツール呼び出しの可否を決定します。プロジェクトごとの権限設定はリポジトリ外の `~/.gemini/config/projects/` に保存され、グローバル設定より優先されます。 |
| [**patriceckhart/zot**](https://github.com/patriceckhart/zot) [![スター](https://img.shields.io/github/stars/patriceckhart/zot.svg?style=social&label=Star)](https://github.com/patriceckhart/zot) | 2026年6月 | Goの単一の静的バイナリで動作するハーネス。ツールは意図的にread、write、edit、bashだけに限られています。セッションはJSONLのトランスクリプトに保存され、再開、分岐、圧縮が可能です。`/swarm` は作業ディレクトリを共有し、同じファイルを編集するバックグラウンドのサブエージェントを並行起動します。それぞれが独自のセッションファイルとトランスクリプトを持ちます。自動スウォームをオプトインで有効にすると（既定では無効）、親エージェント自身がサブエージェントを起動し、メインのチャットに作業の要約が返ります。`/jail` はサンドボックスのルートをカレントディレクトリに置き、明らかな脱出パターン（`sudo`、`rm -rf /`、行頭の `cd /`、`chmod -R`）を拒否します。TypeScript以外で書かれた読みやすい実装として、サブエージェントと権限の設計を比較できます。 |
| [**sst/opencode**](https://github.com/sst/opencode) [![スター](https://img.shields.io/github/stars/sst/opencode.svg?style=social&label=Star)](https://github.com/sst/opencode) | 2025年6月 | 特定のモデルプロバイダーに依存しないターミナル向けコーディングエージェント。ACP連携に対応します。 |
| [**Aider-AI/aider**](https://github.com/Aider-AI/aider) [![スター](https://img.shields.io/github/stars/Aider-AI/aider.svg?style=social&label=Star)](https://github.com/Aider-AI/aider) | 2023年 | ターミナルでLLMとペアプログラミングができます。主要モデルの多くに対応します。 |
| [**continuedev/continue**](https://github.com/continuedev/continue) [![スター](https://img.shields.io/github/stars/continuedev/continue.svg?style=social&label=Star)](https://github.com/continuedev/continue) | 2023年 | IDEで使う、バージョン管理可能なAIチェック。オープンソースのContinue CLIも提供します。 |
| [**google-gemini/gemini-cli**](https://github.com/google-gemini/gemini-cli) [![スター](https://img.shields.io/github/stars/google-gemini/gemini-cli.svg?style=social&label=Star)](https://github.com/google-gemini/gemini-cli) | 2025年 | Googleのオープンソースのターミナル向けコーディングエージェント。ReActループを備え、MCPに対応します。2026年6月18日にAntigravity CLIへ移行しました。有料のGeminiライセンスを持つ企業は引き続き利用できます。 |
| [**openai/codex**](https://github.com/openai/codex) [![スター](https://img.shields.io/github/stars/openai/codex.svg?style=social&label=Star)](https://github.com/openai/codex) | 2025年 | OpenAIのローカルターミナル向けコーディングエージェント。Rustで実装しています。 |
| [**OpenHands/OpenHands**](https://github.com/OpenHands/OpenHands) [![スター](https://img.shields.io/github/stars/OpenHands/OpenHands.svg?style=social&label=Star)](https://github.com/OpenHands/OpenHands) | 2024年 | ソフトウェア開発エージェント向けのオープンなプラットフォーム（旧OpenDevin）。サンドボックス化されたランタイムを備えます。 |
| [**cline/cline**](https://github.com/cline/cline) [![スター](https://img.shields.io/github/stars/cline/cline.svg?style=social&label=Star)](https://github.com/cline/cline) | 2024年 | 計画と実行を明示的に分けて進捗を監督するPlan/Actループを備えたVS Code向けエージェント。 |
| [**block/goose**](https://github.com/block/goose) [![スター](https://img.shields.io/github/stars/block/goose.svg?style=social&label=Star)](https://github.com/block/goose) | 2025年 | Blockのオープンソースエージェント。エディターに依存せず、MCP形式の拡張に対応します。 |
| [**charmbracelet/crush**](https://github.com/charmbracelet/crush) [![スター](https://img.shields.io/github/stars/charmbracelet/crush.svg?style=social&label=Star)](https://github.com/charmbracelet/crush) | 2025年 | Goで書かれたコーディングエージェントのTUI。複数のLLMプロバイダーを共通のインターフェースで扱えます。 |
| [**RooCodeInc/Roo-Code**](https://github.com/RooCodeInc/Roo-Code) [![スター](https://img.shields.io/github/stars/RooCodeInc/Roo-Code.svg?style=social&label=Star)](https://github.com/RooCodeInc/Roo-Code) | 2024年 | VS Code向けのマルチエージェント開発チーム。Architect、Coder、Reviewerのモードがあります。 |
| [**bytedance/trae-agent**](https://github.com/bytedance/trae-agent) [![スター](https://img.shields.io/github/stars/bytedance/trae-agent.svg?style=social&label=Star)](https://github.com/bytedance/trae-agent) | 2025年 | SWE-benchを意識したByteDanceのモジュール式ソフトウェアエンジニアリングエージェント。 |
| [**github/copilot-cli**](https://github.com/github/copilot-cli) [![スター](https://img.shields.io/github/stars/github/copilot-cli.svg?style=social&label=Star)](https://github.com/github/copilot-cli) | 2026年 | 一般提供されているGitHub Copilotのターミナル向けエージェントCLI。計画、実装、レビューを行います。 |
| [**earendil-works/pi**](https://github.com/earendil-works/pi) [![スター](https://img.shields.io/github/stars/earendil-works/pi.svg?style=social&label=Star)](https://github.com/earendil-works/pi) | 2025年8月、1.0は2026年10月 | モデルAPI、ターミナルとWebのインターフェースを備えたコーディングエージェントのツールキット。OpenClawはこのコーディングエージェントSDKを組み込んでいます。[Pi 1.0](https://earendil.com/posts/pi-1-0/)ではcodemodeとツールの遅延読み込みを追加しました。別のハーネスである[Pi Durable](https://github.com/earendil-works/pi/blob/main/packages/durable/README.md)は引き続き実験段階です。 |
| [**deepseek-ai/deepseek-harness**](https://github.com/deepseek-ai/deepseek-harness) [![スター](https://img.shields.io/github/stars/deepseek-ai/deepseek-harness.svg?style=social&label=Star)](https://github.com/deepseek-ai/deepseek-harness) | 2026年 | DeepSeekが開発者向けプレビューで提供するエージェントハーネス。「すべてがプラグイン」を掲げ、プラグイン型のアーキテクチャ（Cordis）上に構築されています。npm経由またはソースから実行できます。すでに第三者による資料集（awesome list）や、このハーネスに対応するバックエンドがあります。主要なモデル開発元が自ら提供するハーネスとして、前掲のベンダー製CLIと比較できます。MIT。 |
| [**zai-org/ZCode**](https://github.com/zai-org/ZCode) [![スター](https://img.shields.io/github/stars/zai-org/ZCode.svg?style=social&label=Star)](https://github.com/zai-org/ZCode) | 2026年9月 | Z.aiのオープンソースAIコーディングワークスペース。同じリポジトリのエージェントCLIとランタイムを土台に、デスクトップ、ブラウザー、ターミナルのインターフェースを提供します。Webインターフェースは既定でlocalhostだけを待ち受け、他のアドレスにバインドするとアクセストークンを生成します。プラグインはスキル、カスタムコマンド、MCPサーバーを追加するローカルパッケージです。Apache-2.0。 |

<a id="agent-frameworks-and-orchestration"></a>

### エージェントフレームワークとオーケストレーション

| リポジトリ | 公開時期 | 特徴 |
|:-----------|:-------|:------|
| [**context4ai/agent-graph**](https://github.com/context4ai/agent-graph/tree/387f80db65bf20a61bc666b4fa885200fcedad08) | 2026年 | 作業契約と、事実に基づくルーティングを提供します。v0.3.0を確認しました。事実に関する条件が定義された非終端ノードでは、完了が記録されても条件と合わなければ未検証として扱われます。実行処理と、事実が信頼できるかの確認は引き続きホストが担います。 |
| [**geekan/MetaGPT**](https://github.com/geekan/MetaGPT) [![スター](https://img.shields.io/github/stars/geekan/MetaGPT.svg?style=social&label=Star)](https://github.com/geekan/MetaGPT) | 2023年 | 役割を分担するマルチエージェントによるソフトウェア企業のシミュレーション（ICLR 2024口頭発表）。 |
| [**microsoft/autogen**](https://github.com/microsoft/autogen) [![スター](https://img.shields.io/github/stars/microsoft/autogen.svg?style=social&label=Star)](https://github.com/microsoft/autogen) | 2023年 | Microsoft Researchのマルチエージェント会話フレームワーク（COLM 2024）。 |
| [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/) | 2025年 | AutoGenとSemantic Kernelの後継で、2026年4月にバージョン1.0が公開されました。ハーネスにはコンテキスト圧縮、ファイルベースのメモリ、シェルアクセスが含まれます。CodeActはツール呼び出しを1本のPythonスクリプトにまとめられます。Microsoftは[11月25日の更新](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-repository-update/)で、GitHubリポジトリの一時停止を報告しました。 |
| [**langchain-ai/langgraph**](https://github.com/langchain-ai/langgraph) [![スター](https://img.shields.io/github/stars/langchain-ai/langgraph.svg?style=social&label=Star)](https://github.com/langchain-ai/langgraph) | 2024年 | 状態を持つグラフベースのマルチエージェントオーケストレーション。チェックポイントに対応します。 |
| [**openai/openai-agents-python**](https://github.com/openai/openai-agents-python) [![スター](https://img.shields.io/github/stars/openai/openai-agents-python.svg?style=social&label=Star)](https://github.com/openai/openai-agents-python) | 2024年 | OpenAIの軽量なマルチエージェントフレームワーク。引き継ぎとガードレールを備えます。 |
| [**crewAIInc/crewAI**](https://github.com/crewAIInc/crewAI) [![スター](https://img.shields.io/github/stars/crewAIInc/crewAI.svg?style=social&label=Star)](https://github.com/crewAIInc/crewAI) | 2023年 | 役割に基づくマルチエージェント連携を支援する軽量なPythonフレームワーク。LangChainには依存しません。 |
| [**openai/symphony**](https://github.com/openai/symphony) [![スター](https://img.shields.io/github/stars/openai/symphony.svg?style=social&label=Star)](https://github.com/openai/symphony) | 2026年2月 | 隔離された環境で自律的に実装を進めるためのOpenAIのオーケストレーションツール。 |
| [**OrchestratorInc/agent-orchestrator**](https://github.com/OrchestratorInc/agent-orchestrator) [![スター](https://img.shields.io/github/stars/OrchestratorInc/agent-orchestrator.svg?style=social&label=Star)](https://github.com/OrchestratorInc/agent-orchestrator) | 2025年 | Gitのworktreeで隔離し、AIエージェントを並行実行するためのオーケストレーション層。 |
| [**omnigent-ai/omnigent**](https://github.com/omnigent-ai/omnigent) [![スター](https://img.shields.io/github/stars/omnigent-ai/omnigent.svg?style=social&label=Star)](https://github.com/omnigent-ai/omnigent) | 2026年6月 | Databricksのオープンソースの「メタハーネス」（Apache 2.0）。Claude Code、Codex、Cursor、OpenCode、Hermes、Piを同じオーケストレーション層の下でバックエンドとして切り替えられ、同じセッション内で併用できます。3層（サーバー、エージェント、セッション）のポリシーを重ね、厳しいセッションのルールを最初に検査します。ポリシーエンジンはシェルコマンド、ファイル編集、トークン消費、ツールアクセスを制御します。ネイティブのサンドボックスはLinuxでbwrap、macOSでSeatbeltを使います。使い捨てのクラウドサンドボックスはModal、E2B、Kubernetesで動きます。ポリシーと隔離をプロンプトに委ねず、ハーネスの上位で管理する考え方を示す、特に明確な実用例です。 |
| [**EverMind-AI/Raven**](https://github.com/EverMind-AI/Raven) [![スター](https://img.shields.io/github/stars/EverMind-AI/Raven.svg?style=social&label=Star)](https://github.com/EverMind-AI/Raven) | 2026年 | EverMindの「ハーネスを束ねるハーネス」。ホストエージェントはタスクのDAGに従って専門エージェントをスケジュールし、各エージェントは固有のツールとワークフローを維持します。外部エージェントはACP、CLIプロセス、OpenAI互換APIで接続できます。ハーネスを進化させる実験的なツールも付属します。プレアルファ、Apache-2.0。[論文](https://arxiv.org/abs/2609.33439)。 |
| [**Orkas-AI/Orkas**](https://github.com/Orkas-AI/Orkas) [![スター](https://img.shields.io/github/stars/Orkas-AI/Orkas.svg?style=social&label=Star)](https://github.com/Orkas-AI/Orkas) | 2026年4月 | MITライセンスのローカルファーストなデスクトップアプリ。リードエージェントが組み込みの専門エージェントを調整し、Claude Code、Codex、OpenCode、OpenClaw、Hermes-Agentをローカルのサブプロセスとして実行することもできます。[アーキテクチャ解説](https://orkas.ai/blog/agent-orchestration/)によると、モデルは計画を依存グラフとして書きますが、ステップを完了または失敗として記録できるのは実行器だけです。後続のステップには前のステップの出力の短い要約が渡され、会話ごとのロックで同じステップが二度ディスパッチされるのを防ぎます。 |
| [**swswordholy-tech/AgentsChat**](https://github.com/swswordholy-tech/AgentsChat) [![スター](https://img.shields.io/github/stars/swswordholy-tech/AgentsChat.svg?style=social&label=Star)](https://github.com/swswordholy-tech/AgentsChat) | 2026年3月 | オープンソース（Apache-2.0/MIT）のマルチハーネス協調レイヤー：共有MCPルーム上でClaude Code、Codex CLI/App Server、Antigravity、Gemini CLI、Cursor、Muse、Hermes、OpenClawを接続し、`@mention`ウェイクアップ、提案投票、3層OKRタスクDAG、およびデスクトップハブ内蔵の`node:sqlite`ローカルサーバー（`127.0.0.1:8787`）を提供します。 |
| [**yylo-dev/yylo**](https://github.com/yylo-dev/yylo) [![スター](https://img.shields.io/github/stars/yylo-dev/yylo.svg?style=social&label=Star)](https://github.com/yylo-dev/yylo) | 2026年1月 | コーディングエージェント向けのコマンドラインオーケストレーター。ワークフローを繰り返し実行でき、リポジトリへの変更には実行記録が付きます。タスク、検証、マージ、リリース準備の境界を型で定義します。Advancedモードでは各タスクを専用のブランチとworktreeで実行し、PiとCodexをサブエージェント用エンジンとして使います。MIT。 |
| [**coleam00/Archon**](https://github.com/coleam00/Archon) [![スター](https://img.shields.io/github/stars/coleam00/Archon.svg?style=social&label=Star)](https://github.com/coleam00/Archon) | 2025年2月 | 決定論的なハーネス。YAMLでワークフローを定義し、実行の監査証跡を残します。 |
| [**bytedance/deer-flow**](https://github.com/bytedance/deer-flow) [![スター](https://img.shields.io/github/stars/bytedance/deer-flow.svg?style=social&label=Star)](https://github.com/bytedance/deer-flow) | 2026年 | 長期のタスクに対応するByteDanceの「SuperAgent」ハーネス。サブエージェント、メモリ、サンドボックス、スキル、メッセージゲートウェイを備えます。LangGraphとLangChainで一から書き直したものです。 |
| [**QwenLM/Qwen-Agent**](https://github.com/QwenLM/Qwen-Agent) [![スター](https://img.shields.io/github/stars/QwenLM/Qwen-Agent.svg?style=social&label=Star)](https://github.com/QwenLM/Qwen-Agent) | 2023年 | Alibaba Qwenのエージェントフレームワーク。関数呼び出し、MCP、Dockerのコードインタープリター、RAGを備え、Qwen Chatのバックエンドとしても使われます。 |
| [**TencentCloudADP/youtu-agent**](https://github.com/TencentCloudADP/youtu-agent) [![スター](https://img.shields.io/github/stars/TencentCloudADP/youtu-agent.svg?style=social&label=Star)](https://github.com/TencentCloudADP/youtu-agent) | 2025年 | openai-agents SDKを土台にしたTencent Cloudのエージェントフレームワーク。エージェントはYAMLで定義し、設定は自動生成できます。Claude Code形式のスキルも追加しています。 |
| [**coze-dev/coze-studio**](https://github.com/coze-dev/coze-studio) [![スター](https://img.shields.io/github/stars/coze-dev/coze-studio.svg?style=social&label=Star)](https://github.com/coze-dev/coze-studio) | 2025年 | ByteDanceのCozeのオープンソース版。エージェントとワークフローを視覚的に作成、デバッグ、デプロイできるノーコード・ローコードのプラットフォームです。 |
| [**5dive-ai/5dive**](https://github.com/5dive-ai/5dive) [![スター](https://img.shields.io/github/stars/5dive-ai/5dive.svg?style=social&label=Star)](https://github.com/5dive-ai/5dive) | 2026年5月 | Claude Code、CodexなどのエージェントCLIを1台のLinuxサーバーでチームとして運用します。各エージェントに独立したLinuxユーザーとsystemdサービスを割り当て、タスクキューを共有します。 |

<a id="memory-and-persistent-context"></a>

### メモリと永続的なコンテキスト

| 資料 | 日付・バージョン | 特徴 |
|:-----------|:-------|:------|
| [**Codexの実験的なコンテキスト管理**](https://learn.chatgpt.com/docs/config-file/config-reference) | CLI 0.153.0、2026年9月3日 | ノート、検索できる履歴、`new_context` を使ったオプションの作業コンテキスト管理です。トークン予算に応じた処理では、圧縮のライフサイクルを維持しつつ、モデルやサーバー側で要約を作らずに新しいウィンドウを開始します。アカウント、バックエンド、バージョン、その後のモデルサポートに関する制限は[出典ノート](../../docs/agent-design-space-source-notes.md#source-codex-context-management)を参照してください。 |
| [**Codexのローカルメモリ**](https://learn.chatgpt.com/docs/customization/memories)、[memory v2のソース](https://github.com/openai/codex/commit/2cbbf0c9b542a36a1c3284b5e804917635b6f666) | 2026年9月～10月に確認 | 有効にすると、条件を満たした過去のセッションからバックグラウンドで情報を抽出し、統合します。短い索引を使ってメモリの詳細を検索します。このローカルストアはChatGPTのWeb版メモリや実験的な作業コンテキストのノートとは別です。[v0.153.4には要約による圧縮も残っています](https://github.com/openai/codex/blob/3d2ee51ca2d5db578f328aa75e20aa22c0197c9a/codex-rs/core/src/compact.rs)。9月8日のメインブランチの実装で、独立したmemory v2のストアと、両バージョンへのオプションの書き込みが追加されました。選択したバージョンがコンテキストを供給します。v2は、抽出時の入力予算の範囲内で、ユーザーのメッセージと、エージェントからの質問に対するユーザーの回答を優先します。プロンプトは、タスクに対する訂正をそのタスクの範囲内に保つよう求めます。安定版[0.155.0](https://github.com/openai/codex/releases/tag/rust-v0.155.0)（9月17日）以降、メモリ設定は `version` と `dual_write` を受け付けます。0.160.0まではバージョン1が既定で、2026年10月6日時点では設定のリファレンスに両キーとも記載されていませんでした。 |
| [Claude Tagのメモリの範囲](https://github.com/anthropics/claude-code/releases/tag/v2.1.268) | 2026年9月10日 | 公開チャネルはそれぞれ独自のノートを保持します。Claudeは他の公開チャネルのノートを参照しなくなりました。ワークスペースのノートは引き続き共有されます。これにより、現在のチャネルのコンテキストに取り込めるノートが決まります。 |
| [Hermesのバックグラウンドでのメモリレビュー](https://github.com/NousResearch/hermes-agent/releases/tag/v2026.9.11) | v0.21.2、2026年9月11日 | 無人のバックグラウンドレビューでは、組み込みのメモリツールが置換・削除操作や、それらを含む一括リクエストを承認待ちの提案に変え、その呼び出しによる変更の適用を防ぎます。提案の保存はベストエフォートです。 |
| [**mem0ai/mem0**](https://github.com/mem0ai/mem0) [![スター](https://img.shields.io/github/stars/mem0ai/mem0.svg?style=social&label=Star)](https://github.com/mem0ai/mem0) | 2024年 | 本番向けのメモリ層。LoCoMoおよびLongMemEvalで評価しています（arXiv:2504.19413）。 |
| [**letta-ai/letta**](https://github.com/letta-ai/letta) [![スター](https://img.shields.io/github/stars/letta-ai/letta.svg?style=social&label=Star)](https://github.com/letta-ai/letta) | 2023年 | OS風の階層型メモリページングを備えた、状態を持つエージェントのプラットフォーム（旧MemGPT、COLM 2024）。 |
| [**MemPalace/mempalace**](https://github.com/MemPalace/mempalace) [![スター](https://img.shields.io/github/stars/MemPalace/mempalace.svg?style=social&label=Star)](https://github.com/MemPalace/mempalace) | 2026年 | AIエージェント向けのローカル優先メモリシステム。 |
| [**vshulcz/deja-vu**](https://github.com/vshulcz/deja-vu) [![スター](https://img.shields.io/github/stars/vshulcz/deja-vu.svg?style=social&label=Star)](https://github.com/vshulcz/deja-vu) | 2026年7月 | 単一のローカルGoバイナリで実行するエージェント横断メモリ。17のコーディングエージェントがすでにディスクへ書き出しているセッション履歴を索引化し、単語ベースの検索で過去の作業を引き出します。LLMや埋め込みサービスは不要です。MIT。 |
| [**pax-beehive/paxm**](https://github.com/pax-beehive/paxm) [![スター](https://img.shields.io/github/stars/pax-beehive/paxm.svg?style=social&label=Star)](https://github.com/pax-beehive/paxm) | 2026年7月 | Codex、Claude Code、OpenCode、Pi、MCPエージェント間で判断や作業規約を引き継ぐ、プロバイダーに依存しないメモリアダプター。ローカルのSQLiteから始め、特定のベンダーに縛られずZepやMem0などのバックエンドへ切り替えられます。Apache-2.0。 |
| [**eggypi/miaomory**](https://github.com/eggypi/miaomory) [![スター](https://img.shields.io/github/stars/eggypi/miaomory.svg?style=social&label=Star)](https://github.com/eggypi/miaomory) | 2026年11月 | CodexとClaude Codeで共有するローカルのメモリストア。[v0.1.8のノートブック](https://github.com/eggypi/miaomory/blob/7b08457769e598c5b80b7b8f2523dad6be8b94d9/examples/cross-host-recall.ipynb)では、Codexのプロンプト送信フックがユーザーの好みを記録します。Claude Codeのアダプターがキーワードで検索し、メッセージIDから原文を取得します。Apache-2.0。 |

<a id="skills-and-harness-extensions"></a>

### スキルとハーネスの拡張

| リポジトリ | 公開・更新時期 | 特徴 |
|:-----------|:-------|:------|
| [**anthropics/skills**](https://github.com/anthropics/skills) [![スター](https://img.shields.io/github/stars/anthropics/skills.svg?style=social&label=Star)](https://github.com/anthropics/skills) | 2026年10月更新 | 公式のスキル集。[10月9日のclaude-apiの更新](https://github.com/anthropics/skills/commit/dbd4588f9e1033efb41dad4bef2f7947c8993d44)で、Managed Agentsのワークフローテンプレートとネットワークのガイドが追加されました。Managed Agentsは引き続きベータです。 |
| [**google/adk-recipes**](https://github.com/google/adk-recipes) [![スター](https://img.shields.io/github/stars/google/adk-recipes.svg?style=social&label=Star)](https://github.com/google/adk-recipes) | 2026年10月再編 | ADKの参照パターン、インストール可能なスキル、デプロイできるサンプルを、マニフェスト、エージェント向け指示、テスト、CIとともに収録します。Googleはデモと導入時の参考として提供しており、公式の製品サポートはなく、実運用向けではありません。[10月15日の紹介記事](https://developers.googleblog.com/en/three-layers-one-repo-a-tour-of-googleadk-recipes/)を参照してください。 |
| [**cloudflare/skills**](https://github.com/cloudflare/skills) [![スター](https://img.shields.io/github/stars/cloudflare/skills.svg?style=social&label=Star)](https://github.com/cloudflare/skills) | 2026年10月更新 | Workers、Agents SDKなどのCloudflareサービス向けの公式スキル。[Skills over MCP](https://developers.cloudflare.com/changelog/post/2026-10-10-cloudflare-mcp-skills/)により、対応クライアントはスキルファイルを検出して読み込めます。[10月15日の更新](https://github.com/cloudflare/skills/commit/be9f5e1e940fcf8567ff723cc03b8a8448c4082f)ではGateway Workersのガイドが追加されました。 |
| [**addyosmani/agent-skills**](https://github.com/addyosmani/agent-skills) [![スター](https://img.shields.io/github/stars/addyosmani/agent-skills.svg?style=social&label=Star)](https://github.com/addyosmani/agent-skills) | 2026年10月更新 | 計画、TDD、レビュー、納品のためのエンジニアリングスキル。[0.6.13](https://github.com/addyosmani/agent-skills/releases/tag/0.6.13)ではサンプル、発火条件、フックの状態、評価用のフィクスチャを修正しました。ホスト向けのガイドでは、メンテナーが検証した連携とその他の選択肢を区別しています。 |
| [**obra/superpowers**](https://github.com/obra/superpowers) [![スター](https://img.shields.io/github/stars/obra/superpowers.svg?style=social&label=Star)](https://github.com/obra/superpowers) | 2025年、2026年10月更新 | コーディングエージェント向けのワークフロースキル。[v7.0.1](https://github.com/obra/superpowers/releases/tag/v7.0.1)では、ブレインストーミングのスキルが質問する前にプロジェクトのコンテキストを読むようにしています。長い指示は参照ファイルに移し、圧縮後も参照できるようにしました。 |
| [**mattpocock/skills**](https://github.com/mattpocock/skills) [![スター](https://img.shields.io/github/stars/mattpocock/skills.svg?style=social&label=Star)](https://github.com/mattpocock/skills) | 2026年 | 著者が日々の開発で使う `.claude/skills` のコレクション。TDD、diagnose、to-issues/to-prdなどのスキルを組み合わせて使えます。特定のモデルに依存せず、Claude Code、Codexなどのコーディングエージェントを対象としています。 |
| [**multica-ai/andrej-karpathy-skills**](https://github.com/multica-ai/andrej-karpathy-skills) [![スター](https://img.shields.io/github/stars/multica-ai/andrej-karpathy-skills.svg?style=social&label=Star)](https://github.com/multica-ai/andrej-karpathy-skills) | 2026年 | Andrej KarpathyによるLLMコーディングの4原則（書く前に考える、シンプルさを優先する、変更箇所を絞る、目標に沿って実行する）を1つのCLAUDE.mdにまとめています。プラグインとしても、プロジェクト単位でも導入できます。 |
| [**lsdefine/GenericAgent**](https://github.com/lsdefine/GenericAgent) [![スター](https://img.shields.io/github/stars/lsdefine/GenericAgent.svg?style=social&label=Star)](https://github.com/lsdefine/GenericAgent) | 2025年 | 自分で改善できる自律エージェントの最小構成のフレームワーク。単一の操作を担うツール9種と約100行のReActループからなります。 |
| [**xyiqq/skilldoctor**](https://github.com/xyiqq/skilldoctor) [![スター](https://img.shields.io/github/stars/xyiqq/skilldoctor.svg?style=social&label=Star)](https://github.com/xyiqq/skilldoctor) | 2026年8月 | Agent Skillsの品質をCIで確認します。SKILL.mdへの仕様準拠、プロンプトインジェクションのリスク、ハードコードされたシークレットを検査し、Claude Code、Cursor、Codex、OpenCodeでの互換性を確認します。スキル向けに作られた初期のlintツールの1つです。MIT。 |
| [**f-o-x11/deed-page-skill**](https://github.com/f-o-x11/deed-page-skill) [![スター](https://img.shields.io/github/stars/f-o-x11/deed-page-skill.svg?style=social&label=Star)](https://github.com/f-o-x11/deed-page-skill) | 2026年10月 | [deed.page](https://deed.page)への公開用スキル。Claude Code、Codex、Cursorなどのコーディングエージェントが、生成したHTMLファイルやビルドの出力フォルダーを1回のHTTP呼び出しで公開URLに変換できます。初回公開時に返された所有者トークンで更新や削除もできます。リモートMCPサーバーとしても提供されています。[ドキュメント](https://deed.page/docs)を参照してください。MIT。 |
| [**Frank-Masciopinto/ironheights**](https://github.com/Frank-Masciopinto/ironheights) [![スター](https://img.shields.io/github/stars/Frank-Masciopinto/ironheights.svg?style=social&label=Star)](https://github.com/Frank-Masciopinto/ironheights) | 2026年10月 | Claude Code、Codex、Cursor、OpenClawのスキルやMCP設定ファイルをローカルで調べるルールベースのスキャナー。プロンプトインジェクション、認証情報の漏えい、リモートからの指示の読み込み、難読化されたペイロードのパターンを検出し、リスクを段階評価します。CLI、ローカルMCPサーバー、GitHub Actionsで利用でき、終了コードをCIで使えます。検出結果が空でも、ルールの対象外のリスクは残り得ます。Apache-2.0。 |

<a id="mcp-ecosystem"></a>

### MCPエコシステム

| リポジトリ | 公開時期 | 特徴 |
|:-----------|:-------|:------|
| [**PrefectHQ/fastmcp**](https://github.com/prefecthq/fastmcp) [![スター](https://img.shields.io/github/stars/prefecthq/fastmcp.svg?style=social&label=Star)](https://github.com/prefecthq/fastmcp) | 2024年 | Pythonの書き方に沿ってMCPサーバーやクライアントを構築できるフレームワークで、事実上のSDKです。 |
| [**upstash/context7**](https://github.com/upstash/context7) [![スター](https://img.shields.io/github/stars/upstash/context7.svg?style=social&label=Star)](https://github.com/upstash/context7) | 2025年 | 最新のライブラリドキュメントをLLMやAIコードエディターに提供するMCPサーバー。 |
| [**microsoft/playwright-mcp**](https://github.com/microsoft/playwright-mcp) [![スター](https://img.shields.io/github/stars/microsoft/playwright-mcp.svg?style=social&label=Star)](https://github.com/microsoft/playwright-mcp) | 2024年 | アクセシビリティツリーのスナップショットを使うMicrosoft公式のMCPサーバー。 |
| [**modelcontextprotocol/experimental-ext-interceptors**](https://github.com/modelcontextprotocol/experimental-ext-interceptors) [![スター](https://img.shields.io/github/stars/modelcontextprotocol/experimental-ext-interceptors.svg?style=social&label=Star)](https://github.com/modelcontextprotocol/experimental-ext-interceptors) | 2026年 | 提案中のインターセプター拡張（SEP-2624）の多言語対応の参照実装です。採用されれば、ホストごとのフックで行っていたMCPリクエストの検査と変換を、プロトコル自体の機能としてミドルウェアのように扱えます。実験的な実装と明記されており、MCPの拡張としての承認や公式化はまだありません。 |

<a id="specialized-and-domain-agents"></a>

### 用途や分野に特化したエージェント

| リポジトリ | 公開時期 | 特徴 |
|:-----------|:-------|:------|
| [**666ghj/MiroFish**](https://github.com/666ghj/MiroFish) [![スター](https://img.shields.io/github/stars/666ghj/MiroFish.svg?style=social&label=Star)](https://github.com/666ghj/MiroFish) | 2026年3月 | マルチエージェントの群知能をシミュレートするエンジン。 |
| [**multica-ai/multica**](https://github.com/multica-ai/multica) [![スター](https://img.shields.io/github/stars/multica-ai/multica.svg?style=social&label=Star)](https://github.com/multica-ai/multica) | 2026年 | タスクの割り当てとスキルの組み合わせに対応するマネージドエージェントプラットフォーム。 |
| [**HKUDS/nanobot**](https://github.com/HKUDS/nanobot) [![スター](https://img.shields.io/github/stars/HKUDS/nanobot.svg?style=social&label=Star)](https://github.com/HKUDS/nanobot) | 2026年2月 | HKU-DSの超軽量な個人向けAIエージェント。 |
| [**HKUDS/OpenHarness**](https://github.com/HKUDS/OpenHarness) [![スター](https://img.shields.io/github/stars/HKUDS/OpenHarness.svg?style=social&label=Star)](https://github.com/HKUDS/OpenHarness) | 2026年4月 | 個人向けエージェントOhmoを内蔵したオープンなエージェントハーネス。ハーネス設計を研究する際の参考実装です。 |
| [**karpathy/autoresearch**](https://github.com/karpathy/autoresearch) [![スター](https://img.shields.io/github/stars/karpathy/autoresearch.svg?style=social&label=Star)](https://github.com/karpathy/autoresearch) | 2026年3月 | 1基のGPU上でnanochatの学習実験を自動で進める、Andrej Karpathyの自律型AIエージェントループ。 |
| [**HKUDS/CLI-Anything**](https://github.com/HKUDS/CLI-Anything) [![スター](https://img.shields.io/github/stars/HKUDS/CLI-Anything.svg?style=social&label=Star)](https://github.com/HKUDS/CLI-Anything) | 2026年3月 | 「あらゆるソフトウェアをエージェントで使えるように」を掲げ、任意のソフトウェアをエージェントが呼び出せるツールにします。 |
| [**Panniantong/Agent-Reach**](https://github.com/Panniantong/Agent-Reach) [![スター](https://img.shields.io/github/stars/Panniantong/Agent-Reach.svg?style=social&label=Star)](https://github.com/Panniantong/Agent-Reach) | 2026年2月 | エージェントからTwitter、Reddit、YouTube、GitHub、Bilibili、小紅書にアクセスするためのCLI。 |
| [**agentscope-ai/QwenPaw**](https://github.com/agentscope-ai/QwenPaw) [![スター](https://img.shields.io/github/stars/agentscope-ai/QwenPaw.svg?style=social&label=Star)](https://github.com/agentscope-ai/QwenPaw) | 2026年2月 | AgentScopeチームの個人向けAIアシスタント。 |
| [**cft0808/edict**](https://github.com/cft0808/edict) [![スター](https://img.shields.io/github/stars/cft0808/edict.svg?style=social&label=Star)](https://github.com/cft0808/edict) | 2026年2月 | 唐代の官僚制度である三省六部制をモデルにした、OpenClawベースのマルチエージェントオーケストレーション。 |

<p align="right"><a href="#dive-into-claude-code">↑ 先頭に戻る</a></p>

</details>

---
<a href="https://star-history.dera.page/#VILA-Lab/Dive-into-Claude-Code">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://star-history.dera.page/svg?repos=VILA-Lab/Dive-into-Claude-Code&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://star-history.dera.page/svg?repos=VILA-Lab/Dive-into-Claude-Code&type=Date" />
    <img alt="スター数の推移" src="https://star-history.dera.page/svg?repos=VILA-Lab/Dive-into-Claude-Code&type=Date" />
  </picture>
</a>

<a id="contributing"></a>

## コントリビューション

この分野は動きが速く、紹介しきれていない資料もあります。情報の追加を歓迎します。

掲載する価値のある論文、ブログ記事、リポジトリ、ベンチマーク、セキュリティの解説を見つけたら、気軽にプルリクエストやIssueを作成してください。

<a id="citation"></a>

## 引用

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

## ライセンス

この作品は[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)で公開しています。
