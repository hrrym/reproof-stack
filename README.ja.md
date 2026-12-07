# Reproof Stack

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md)

> 必要な証明は決して削らない。同じ証明を二度作らない。

**Reproof Stack** は、長時間のテスト、全量検証、受入実行、独立監査、再証明といった高コストな証明作業のための意思決定規律を提供する Agent Skill です。

[pstack-claude](https://github.com/michael-denyer/pstack-claude) に着想を得た検証ファーストのワークフローを導入すると、エージェントが推測ではなく証拠ベースで作業を裏づけるようになります。しかし厳格な検証を回し始めると、次に直面するのが **再証明コストの爆発** です。数分の証跡修正が 5 時間の全量再実行を引き起こしたり、並列ワーカーが同じ共通検証を何度も繰り返したりします。

Reproof Stack は、証明強度を一切緩めず、契約や権限境界も侵さずに、この 2 番目の課題を整理するためのスキルです。

## 主な特徴

- **分析と権限の明確な分離**: 本スキルは分析結果のみを返し、実行省略や再利用の許可は一切与えません。テストのスキップ、証跡の再利用、ゲートの迂回、鮮度・独立性要件の緩和は承認しません。技術的に再利用可能でも契約が再実行を求めている場合は `RUN_AS_REQUIRED` と判定し、`FOLLOWUP` に改善提案を記録します。
- **混同されやすい 4 概念の切り分け**:
  - **Computation reuse（計算の再利用）** — 同一入力に対する純粋計算の再実行を避けること。
  - **Evidence reuse（証跡の再利用）** — 有効な既存成果物を再生成せずに引用すること。
  - **Execution provenance（実行来歴）** — 誰が・どの入力で・どの環境で実行し、正常終了したかの証明（バイト列やハッシュの一致だけでは独立実行の証明になりません）。
  - **Result ingestion（結果の取り込み）** — 実行そのものと、パーサ・転送・収集スクリプトの失敗を切り分けて診断すること。
- **2 つの運用モード**:
  - **実行時判定**（`RUN` / `SCOPED_RUN` / `REUSE_CANDIDATE` / `RUN_AS_REQUIRED` / `HOLD`）: 高コストな検証を開始・再実行する直前に適用します。
  - **設計時チェック**（*Before a requirement becomes binding*）: 高コストな証明要件を新規追加・強化する前に、`GOAL_SERVED`、`PROOF_PROPERTY_PRESERVED`、`WHY_NARROWER_PROOF_IS_INSUFFICIENT`、`INVALIDATION_EFFECT` を点検します。
- **フェイルクローズ原則**: 依存関係が不明なら dirty 扱い。契約が不明ならスキップ・スコープ限定・再利用の許可は成立していないものとして扱います。
- **軽量チェックには介入しない**: 分析コストがチェック自体を上回る高速なローカル検証では適用しない設計です。

## インストール

`reproof-stack` は依存関係ゼロの純粋なスキル（`skills/reproof-stack/SKILL.md` + `references/examples.md`）として構成されており、主要ハーネス向けのネイティブマニフェストを同梱しています。

### Agent Skills CLI（クロスハーネス）

```bash
npx skills add hrrym/reproof-stack
```

### Claude Code

```text
/plugin marketplace add hrrym/reproof-stack
/plugin install reproof-stack@reproof-stack
```

### Codex

本リポジトリの `.agents/plugins/marketplace.json` / `.codex-plugin/plugin.json` から導入するか、`skills/reproof-stack/` を Codex のスキルディレクトリ（`~/.codex/skills/reproof-stack` または `.agents/skills/reproof-stack`）へ配置してください。

### Antigravity

プラグイン（`.antigravity-plugin/plugin.json`）として導入するか、`skills/reproof-stack/` をワークスペースの `.agents/skills/reproof-stack` またはグローバルのスキルディレクトリへ配置してください。

### GitHub Copilot / Cursor / その他のハーネス

`skills/reproof-stack/` を各ハーネスのスキルディレクトリ（例: `.agents/skills/reproof-stack` や `.cursor/skills/reproof-stack`）へコピーまたはシンボリックリンクしてください。

## リポジトリ構成

```text
reproof-stack/
├── .agents/plugins/marketplace.json   # Codex プラグインマーケットプレイス定義
├── .antigravity-plugin/plugin.json    # Antigravity プラグイン定義
├── .claude-plugin/
│   ├── marketplace.json               # Claude Code マーケットプレイス定義
│   └── plugin.json                    # Claude Code プラグイン定義
├── .codex-plugin/plugin.json          # Codex プラグイン定義
├── .github/plugin/plugin.json         # GitHub Copilot プラグイン定義
├── skills/
│   └── reproof-stack/
│       ├── SKILL.md                   # スキル本体
│       └── references/
│           └── examples.md            # 一般化された 6 つの実例ケース
├── LICENSE
└── README.md
```

## 謝辞

[pstack-claude](https://github.com/michael-denyer/pstack-claude)（および Lauren Tan 氏による原案 `pstack`）の検証ファーストなワークフロー規律から着想を得ています。

## ライセンス

[MIT](LICENSE)
