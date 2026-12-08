[English](README.md) | **日本語** | [한국어](README_KO.md) · [← プロジェクト一覧](../../README_JA.md)

# コンテンツ制作ワークフロー — 2つのAIが制作とレビューを行い、人が承認する

実務上の業務ニーズをもとに設計した、エージェンティックワークフローのプロジェクトです。
ここでは設計、実装、実行による検証の内容を紹介します。

## 1. 業務課題

AIツール間でプロンプトと成果物を手作業で受け渡すのは手間がかかり、レビュー基準も
会話ごとにばらつきが生じます。役割、チェック、終了条件を定義したワークフローに
置き換えました。

## 2. ワークフロー

```mermaid
flowchart TD
    Q["Natural language request"] --> V["Check scope and required decisions"]
    V -- Missing --> W(["Ask the user"])
    W --> V
    V --> P["Planning: Model A"]
    P --> AP(["Plan approval, optional"])
    AP --> M["Drafting: Model B"]
    M --> R["Review: rules and Model A"]
    R -- "Issues, up to 2 rounds" --> X["Revision: Model B"]
    X --> R
    R -- Passed --> F["Final validation and report"]
    R -- "Limit reached" --> S["Stop with unapproved draft"]
    F --> H(["Human sign-off"])
```

計画の承認は、依頼ごとに有効化できる工程です。

## 3. 設計のポイント

| 観点 | 設計内容 |
|---|---|
| 役割分担 | 原則として、一方のモデルが企画とレビュー、もう一方が制作と修正を担当 |
| 二重レビュー | ルールチェック（禁止表現、未確認の情報、件数）と、モデルによる文脈レビュー |
| 再発チェック | 修正後に、解決済みの問題が再発していないかを確認 |
| 意思決定ゲート | 必要な決定が欠けている場合は、推測せずに停止して質問 |
| 版に紐づく承認 | 最終承認は特定の版に対して有効で、変更があれば無効化 |
| 終了条件 | 修正回数、モデル呼び出し回数、時間の上限、利用者による中断と再開 |
| 安全対策 | モデルのツール利用は無効化または読み取り専用。公開・決済の機能はなし |
| 入力の分離 | 個人設定がモデルの入力に混入することを実験で確認し、修正 |

## 4. システム構成

```mermaid
flowchart TD
    U(["User"]) --> UI["Local web UI"]
    UI --> O["Orchestrator<br/>state machine and limits"]
    O --> C["Rule checks"]
    O --> A["Model adapters"]
    A --> CL["Claude Code CLI"]
    A --> CX["Codex CLI"]
    O --> FS[("Files: state, versions, approvals, logs")]
```

Python標準ライブラリ、ローカルWeb画面、Claude Code CLI、Codex CLIで構成しています。

## 5. 架空データによる例

説明のための架空の例であり、実際の実行結果ではありません。

| 工程 | 例 |
|---|---|
| 依頼 | 「デスクライトを紹介するブログ原稿を1本作成してください」 |
| ルールチェック | 根拠のない電池持続時間の数値を指摘 |
| 修正 | 数値を削除し、使い方を中心とした文に書き換え |
| 承認 | 担当者が修正版を確認して確定 |

## 6. 検証と現在の対応範囲

- 企画からレビュー・修正までの流れを、実際のAIモデルで実行して検証しました（テスト・練習実行を含む）。
- 成果物は企画書とテキスト原稿です。画像・動画の制作、公開、効果データの収集は未実装です。
- 工程の遷移はコードが制御しており、完全な自律型エージェントではありません。
- コンテンツの品質や事業成果は測定していません。
