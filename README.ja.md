# Idea Gatekeeper

**トークンやコードを使う前に、そのアイデアが作る価値があるかを判断する。**

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/README-English-287e84?style=for-the-badge" alt="English" height="28"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/README-Espa%C3%B1ol-287e84?style=for-the-badge" alt="Español" height="28"></a>
  <a href="./README.pt.md"><img src="https://img.shields.io/badge/README-Portugu%C3%AAs-287e84?style=for-the-badge" alt="Português" height="28"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/README-Fran%C3%A7ais-287e84?style=for-the-badge" alt="Français" height="28"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/README-%E6%97%A5%E6%9C%AC%E8%AA%9E-287e84?style=for-the-badge" alt="日本語" height="28"></a>
  <a href="./README.zh.md"><img src="https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-287e84?style=for-the-badge" alt="中文" height="28"></a>
</p>

<p>
  <a href="https://github.com/MrErov/idea-gatekeeper/releases"><img src="https://img.shields.io/github/v/release/MrErov/idea-gatekeeper?style=for-the-badge" alt="最新リリース" height="28"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-397b53?style=for-the-badge" alt="ライセンス: MIT" height="28"></a>
</p>

<p>
  <img src="readme/assets/hero.svg" width="100%" alt="Idea Gatekeeper: Markdown だけで行う事前アイデア評価。CRITIC、ARCHITECT、SCORECARD が YAML 判定を生成。実際の例の出力: PIVOT。Alpha 0.1.0、MIT。">
</p>

Idea Gatekeeper は、ハーネスに依存せず、Markdown だけで書かれた事前評価スキルです。ビジネスアイデア、ハッカソンのプロジェクト、新しいリポジトリ、機能提案を、敵対的なクリティック、明示的な非目標を伴う MVP カット、構造化された YAML の判定で評価します。

**ステータス: alpha `0.1.0`。** 小さな個人向けスキルであり、ホスト型サービスでも自動ゲートでもありません。出力契約は [`AGENTS.md`](AGENTS.md) に文書化されていますが、現時点でそれを強制する仕組みはありません。

**持ち込むもの:** アイデアと、それについて実際に分かっていること（メモ、ファイル、または `unknown`）。**得られるもの:** YAML 判定、その根拠となる質問とエビデンス、最小 MVP、明示的な非目標、次のステップを含む Markdown 成果物。

## LLM にそのまま聞くのではなく、これを使う理由

- **1 つのプロンプトではなく、3 つのゲート。** [CRITIC](CRITIC.md) はキル前提（kill assumption）——これが誤っているとアイデアの存在理由がなくなる前提——を明示し、確認できた時点で早めに停止します。[ARCHITECT](ARCHITECT.md) は元に戻せる MVP まで削り、[SCORECARD](SCORECARD.md) が判定を書きます。
- **スコアは確信度ではない。** `viability_score` は前提が正しい場合の可能性を評価し、`evidence_level` は実際に観察された内容を記録します。`evidence_level: assumptions` から `APPROVED` を出すことはできません。
- **2 つのモードとファストパス。** 製品・サービスには `business`、機能・リポジトリには `repo`（質問の前にターゲットリポジトリを読み取り専用で確認します）、ハッカソンや厳しい締切には 3 問のファストパスがあります。
- **ランタイム不要。** Markdown ファイル 4 つと任意のサンプルのみ。パッケージ、データベース、SDK、ダッシュボードはありません。
- **エージェントが読める判定。** YAML フロントマターにより、後続ステップは散文を解析せずに判定を利用できます（採用する場合）。

これは**市場調査ではありません**（Web ブラウジングや TAM/SAM/SOM の算出は行いません）。**仕様レビューやコードレビューでもなく**、アイデアが成功することを保証するものでもありません。

## クイックスタート

Idea Gatekeeper はプレーンな Markdown です。ランタイム、パッケージ、ビルド手順はありません。

**最速の方法（インストール不要）:** URL を読めるエージェントなら、次のプロンプトを貼り、最後の行を置き換えます:

```text
回答する前に次の 4 ファイルを読んでください:
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SKILL.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/CRITIC.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/ARCHITECT.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SCORECARD.md

その後、このアイデアに Idea Gatekeeper を適用してください: <あなたのアイデア>
```

エージェントが URL を読めない場合は、リポジトリをクローンするか、4 ファイルをコンテキストに貼り付けてください。モード別のすぐ使えるプロンプトは [`templates/prompts.md`](templates/prompts.md) にあります。

OpenCode スキルとしてインストールするには、リポジトリをクローン（またはダウンロード）し、そのフォルダから:

```bash
git clone https://github.com/MrErov/idea-gatekeeper.git
mkdir -p ~/.config/opencode/skills
cp -r idea-gatekeeper ~/.config/opencode/skills/idea-gatekeeper
```

これらのコマンドは POSIX シェル（macOS、Linux、WSL）を前提としています。Windows ではフォルダを `%USERPROFILE%\.config\opencode\skills\idea-gatekeeper` にコピーしてください。

その他のハーネスやチャットモデルでは、[`SKILL.md`](SKILL.md)、[`CRITIC.md`](CRITIC.md)、[`ARCHITECT.md`](ARCHITECT.md)、[`SCORECARD.md`](SCORECARD.md) をコンテキストに追加し、アイデアの評価を依頼してください。[`templates/idea.template.md`](templates/idea.template.md) は任意の入力テンプレートです。

次にアイデアを送ります:

```text
このビジネスアイデアに Idea Gatekeeper を使ってください:
<アイデア、ユーザー、現在の代替手段、エビデンス、制約を記述>
```

リポジトリの機能については `repo` モードを使います: `このリポジトリの機能提案を Idea Gatekeeper（repo モード）で評価してください: ...`。ハッカソンや厳しい締切には下のファストパスを使います: 3 問、1 デモの MVP、非目標。モードはリクエストから推定され、曖昧な場合はスキルが一度だけ確認します。

スキルはチャットに成果物を返し、保存するか提案します。直接書き込む場合は、*「成果物を `specs/idea-eval.md` に書いてください。」* と追加します。

## ハッカソン・ファストパス

チームに何日もなく数分しかないときに、何を作るかを選ぶためのファストパスです。最大 3 つの重要な質問をし、1 デモの MVP まで削り、**作らないもの** のリストを必須にします。

1. **締切から始める。** 送信例: `ファストパス: ハッカソンで残り 10 分です。<アイデア> を作るべきですか？` スキルは制限時間とキル前提を示し、1 回に 1 つずつ質問します（最大 3 問）。キル前提が確認されたら早めに停止します。
2. **分かっていることで答える。** 問題を抱える具体的な人々と、現在使っている手段を挙げます。曖昧な回答はエビデンスではなく前提として扱われ、それしかなければ判定は `PIVOT` または `REJECTED` に制限されます。
3. **判定を読む。** `REJECTED` は今すぐアイデアを変える、`PIVOT` は最小の実験を行うかデモを絞る、`APPROVED` は具体的な MVP と `partial` または `validated` のエビデンスが必要です。
4. **進める場合は MVP だけを作る。** 1 デモの MVP、終了基準、**作らないもの** のリストを守ります。記録を残したい場合は `specs/idea-eval.md` への保存を依頼します。

実例: [`examples/003-hackathon/`](examples/003-hackathon/idea.md) は、フードトラック向けのオフラインファースト QR メニュー（架空）にファストパスを適用し、質問 2 の後に `PIVOT` で停止します。

これはスコープと go / pivot / no-go の推奨であり、市場調査でも、デモの成功や受賞を保証するものでもありません。

## 実際の例

| 例 | モード | 判定 | エビデンス | 示すもの |
| --- | --- | --- | --- | --- |
| [`001-business`](examples/001-business/idea.md) | `business` | `PIVOT` | `assumptions` | 前提のみのエビデンスでは判定が `PIVOT` に制限される |
| [`002-repo`](examples/002-repo/idea.md) | `repo` | `APPROVED` | `partial` | リポジトリの読み取り専用調査と既存コードの再利用 |
| [`003-hackathon`](examples/003-hackathon/idea.md) | `business`、ファストパス | `PIVOT` | `assumptions` | キル前提が確認され、質問 2 で早期終了 |

[`examples/001-business/`](examples/001-business/idea.md) は、架空のビジネスアイデア LatePay の完全なドライランです（名前と数字は例示）。評価は次のように始まります:

```yaml
---
phase: -1-idea-eval
mode: business
status: PIVOT
viability_score: 6
overengineering_risk: MEDIUM
mvp_ready: true
evidence_level: assumptions
---
```

エビデンスは前提のみなので、判定ルールにより結果は `PIVOT` に制限されます。次のステップはコードを書く前の最小の実験です。完全な出力は [`examples/001-business/idea-eval.md`](examples/001-business/idea-eval.md) にあります。[`examples/002-repo/`](examples/002-repo/idea.md) は `repo` モードの例で、ファイルと issue に裏付けられた機能を `APPROVED`、`evidence_level: partial` と評価しています。

## 仕組み

<p>
  <img src="readme/assets/workflow.svg" width="100%" alt="ワークフロー: CRITIC（キル前提）、ARCHITECT（MVP と非目標）、SCORECARD（YAML 判定）、成果物 specs/idea-eval.md。CRITIC がキル前提を確認すると、REJECTED または PIVOT で早めに停止します。">
</p>

メインの流れは **CRITIC → ARCHITECT → SCORECARD → 成果物** です。CRITIC はキル前提を示し、1 回に 1 つずつ質問します（最大 5 問、ファストパスでは 3 問）。質問 1 または 2 でキル前提が確認されたら早めに停止し、`REJECTED` または `PIVOT` を提案します。早期終了でも完全な成果物を出力し、未回答の質問はオープンリスクとして記録します。次に ARCHITECT が最小 MVP、最小の実験、新しい可動部が最も少ないスタック、必須の **作らないもの** リストを定義します。SCORECARD は YAML フロントマター付きで成果物を書き、判定はフロントマターのみから決まり、散文がそれを説明します。

## 判定とエビデンス

| `status` | 意味 | 典型的な次のステップ |
| --- | --- | --- |
| `APPROVED` | 信頼できる問題、具体的な MVP、より単純な代替手段なし。`mvp_ready: true` と `partial` または `validated` のエビデンスが必要 | 人間の責任者が決めればコンテキストと仕様へ進む |
| `PIVOT` | 問題は実在するかもしれないが、アプローチ、スコープ、エビデンスが不十分。エビデンスが前提のみの場合の最大判定 | 最小の実験を行い、再評価する |
| `REJECTED` | キル前提が確認された、説得力のある問題がない、またはより単純な代替手段が既に解決している | 作らない。新しいエビデンスがある場合のみ再開 |

`viability_score`（1–10）は前提が正しい場合の可能性を測るもので、確信度ではありません。`evidence_level` は評価を支える実世界のエビデンスを記録します。完全なルールは [`SCORECARD.md`](SCORECARD.md) にあります。

- `assumptions`: アイデアの文面または信念のみ。外部エビデンスなし。
- `partial`: 何らかの実シグナル（個人の経験、リポジトリのファイルや issue、少数のユーザー、観察された支出）があるが、重要なギャップが残る。
- `validated`: 意見以外の実世界のエビデンス（インタビュー、測定された利用、リポジトリの指標、支払いまたはコミットメント）。

## 成果物の契約

すべての成果物は、正確にこれらの YAML キーで始まります: `phase`（`-1-idea-eval`）、`mode`（`business` | `repo`）、`status`（`APPROVED` | `PIVOT` | `REJECTED`）、`viability_score`（1–10 の整数）、`overengineering_risk`（`LOW` | `MEDIUM` | `HIGH`）、`mvp_ready`（`true` | `false`）、`evidence_level`（`assumptions` | `partial` | `validated`）。推奨パスは `specs/idea-eval.md` です。

整合性ルール: `evidence_level: assumptions` は `PIVOT` または `REJECTED` のみ。`APPROVED` には `mvp_ready: true` と `partial` または `validated` のエビデンスが必要。高い `viability_score` が低いエビデンスを覆すことはありません。

[`AGENTS.md`](AGENTS.md) は後続エージェント向けの文書上の契約を定義しています: 判定にはフロントマターだけを読み、ファイルがなければ「評価なし」、不正なフロントマターは未承認として扱い、判定を編集しない。このリポジトリに契約を強制する仕組みはありません。

## 制限

- **市場調査ではない。** 既定では Web を閲覧せず、市場規模を推定せず、競合を確認しません。
- **エビデンスは自己申告。** `evidence_level` はスキルやユーザーが示せた内容を記録するもので、暗号学的な証明ではありません。
- **判定は推奨。** 人間の責任者（スキルファイルでは Navigator と呼びます）が意思決定し、新しいエビデンスで覆すことができます。
- **自動ゲートではない。** 後続エージェントは採用を選ぶ必要があり、ここでは `APPROVED`、`PIVOT`、`REJECTED` を強制しません。
- **サンプルは例示。** サンプル内の名前、リポジトリ、issue、数字は架空です。
- **Alpha。** バージョン `0.1.0` が最初のリリースです。小さな調整が入る可能性があります。

## 先行事例

| プロジェクト | 焦点 | Idea Gatekeeper との違い |
| --- | --- | --- |
| [`idea-validator-claude-skill`](https://github.com/ananyam11/idea-validator-claude-skill) | 7 タブ構成のビジネスアイデア分析成果物を生成する Claude スキル | 多タブ成果物の代わりに、`repo` モードと YAML 判定付きの短い Markdown 成果物を追加 |
| [`jtbd-idea-validator-agent`](https://github.com/jmanhype/jtbd-idea-validator-agent) / [`AI-Startup-Idea-Validator`](https://github.com/Nikki03-tech/Ai-startup-idea-validator) | Python ランタイムを持つ検証エージェント（例: Jobs-to-be-Done パイプライン、マルチエージェント調査と MVP 推奨） | Markdown のみ。ランタイム、依存関係、インフラは不要 |
| [`idea-scout`](https://github.com/Mathews-Tom/idea-scout) | 並列の市場調査、競合分析、採点付き GO/CAUTION/NO-GO レポートを備えた検証パイプライン | 軽量なスキル 1 つ、狙いを絞った 3–5 問、自動調査なし |
| 仕様駆動開発ツール（例: [`mcp-server-spec-driven-development`](https://github.com/formulahendry/mcp-server-spec-driven-development) と [Keel Nav](https://github.com/MrErov/keel-nav)） | 仕様と実装の流れをコード前に構造化 | Phase 0 や仕様が存在する前に実行し、そのアイデアが仕様に値するかを判断。補完的であり代替ではない |

市場規模の算出やマルチエージェント調査が必要なら、調査ツールを使ってください。Idea Gatekeeper は素早い go / pivot / no-go の判断のためのものです。

## Keel Nav と Poseidon Agent の関係

Idea Gatekeeper は任意の事前評価コンパニオンであり、[Keel Nav](https://github.com/MrErov/keel-nav) の 5 フェーズフローの一部ではなく、Keel Nav や [Poseidon Agent](https://github.com/MrErov/poseidon-agent) を変更しません。

- Keel Nav の Goldfish Audit（Phase 1）は**仕様**をリポジトリに対してレビューします。Idea Gatekeeper は仕様が存在する前に**アイデア**をレビューします。
- Poseidon Agent は現在 `specs/idea-eval.md` を読みません。[`AGENTS.md`](AGENTS.md) の契約は、将来それを採用するあらゆるエージェントやワークフローで利用できます。

## ステータスとコントリビューション

Alpha `0.1.0`。変更は [`CHANGELOG.md`](CHANGELOG.md)、コントリビューションのルールは [`CONTRIBUTING.md`](CONTRIBUTING.md) にあります。

## ライセンス

MIT。[`LICENSE`](LICENSE) を参照してください。
