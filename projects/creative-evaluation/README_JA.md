[English](README.md) | **日本語** | [한국어](README_KO.md) · [← プロジェクト一覧](../../README_JA.md)

# 広告クリエイティブ評価エージェント — 実績の数値と素材の解釈をつなぐ

実務上の課題を解決するために取り組んだAXプロジェクトです。実際の広告素材を対象にClaudeとOpenAIのモデルによる分析結果を比較し、評価結果を実務に活用しました。

## 1. 業務課題

- 素材の評価基準を一貫して適用することが難しい。
- データの少ない素材は、早計に判断してしまいやすい。
- 効率が最も高い素材と、予算を多く消化した素材が異なる場合がある。
- 実績の数値だけでは、素材の何が反応につながったのか分からない。
- AIに任せる前に、どのモデルがこの業務に適しているかを検証する必要がある。

## 2. アプローチ

| 段階 | 問い | 方法 |
|---|---|---|
| 定量評価 | 実績はどうか | ルールエンジン |
| 定性評価 | 素材に何が含まれているか | マルチモーダルLLM |
| モデル検証 | どのモデルが業務に適しているか | ブラインドベンチマーク |
| 統合 | 解釈は実績を説明できるか | 設計（人のフィードバックを含む） |

AIには実績を伝えません。結果に合わせた解釈を防ぐためです。AIの判断がルールエンジンの実績判定を覆さない設計としています。

## 3. ワークフロー

実線は実装済み、点線は設計段階、角丸の枠は人が行う作業です。

```mermaid
flowchart TD
    D["Ad performance data"] --> E1["Engine 01<br/>Rule-based performance evaluation"]
    E1 --> R["Performance report"]
    A["Images and videos"] --> P["Frame extraction and transcription"]
    P --> E2["Engine 02<br/>Multimodal analysis, blind to performance"]
    E2 --> BM["Claude vs OpenAI blind benchmark"]
    BM --> U(["Results applied to daily work"])
    R -.-> E3["Engine 03<br/>Integrate performance and AI insight"]
    E2 -.-> E3
    E3 -.-> H(["Human feedback"])
    H -.-> T["Criteria backtesting"]
```

## 4. 評価フレームワーク

**定量評価**
- 比較可能な素材の合計値から基準値を算出
- まずサンプルの十分性を確認し、不足する場合は判定を保留
- 効率と予算消化の両面から分類
- すべての判定に根拠となる指標と推奨アクションを付与
- 代表となる優良素材の候補が分かれる場合は、人が決定

**定性評価**
- 冒頭数秒、フックの型、商品の登場タイミング、オファー、実演、信頼要素、CTAなどの観察項目を定義
- 想定反応、確信度、判断理由、限界をあわせて出力

## 5. ブラインドベンチマーク

印象ではなく、同一条件の比較によってモデルを検証するために設計しました。

```mermaid
flowchart TD
    S["Source creatives"] --> B["Copy with anonymous IDs"]
    B --> C(["Cost estimate and approval"])
    C --> O["OpenAI model"]
    C --> CL["Claude model"]
    O --> L{"Both runs finished?"}
    CL --> L
    L -- Yes --> G["Unlock actual performance"]
    G --> M["Compare predictions"]
    M --> HR(["Human quality review"])
```

- 両モデルに同じフレーム、文字起こし、出力形式を与えます。
- 両モデルの実行が完了するまで、比較処理は実際の実績を読み込めません。
- 方向性の的中、優良素材の見落とし、過大評価を分けて確認できる構成です。
- 観察の正確性、根拠の質、ハルシネーション、実務での有用性は人が評価する項目としています。

## 6. エラー処理とコスト管理

- 出力形式の検証、欠落・途切れの検知、Claudeの応答の再試行
- 失敗した結果はキャッシュせず、再実行が可能
- 同じ素材・モデル・設定の結果は再利用
- 有料の呼び出し前に想定費用を表示し、承認を取得
- 実行中に判明した問題（動画の形式・容量、応答の項目欠落）に対応

## 7. システム構成

```mermaid
flowchart TD
    subgraph IN["Inputs"]
        X["Ad data in Excel"]
        M["Images and videos"]
    end
    subgraph LOCAL["Local Python application"]
        V["Validation and matching"]
        RE["Rule engine"]
        FR["Frame and audio extraction"]
        G["Cost approval and cache"]
        CMP["Benchmark comparison"]
    end
    subgraph EXT["External AI APIs"]
        STT["Speech to text"]
        LLM["Claude and OpenAI vision models"]
    end
    X --> V --> RE --> OUT["Excel report"]
    M --> FR --> G
    G --> STT --> LLM
    G --> LLM
    LLM --> CMP
```

## 8. 架空データによる例

以下は説明のために作成した**架空のデータ**であり、実際の実行結果ではありません。「統合解釈」は、設計段階（未実装）の統合評価のイメージです。

**タンブラー動画A**

- 実績評価: 基準以上
- サンプル: 十分
- AIの観察: 冒頭で保温力の比較実演
- AIの想定反応: 高
- 統合解釈（設計）: 解釈と実績が一致

**タンブラー画像B**

- 実績評価: 基準未満
- サンプル: 十分
- AIの観察: カラー展開が中心、特典表示が小さい
- AIの想定反応: 高
- 統合解釈（設計）: AIの過大評価、要確認

**タンブラー動画C**

- 実績評価: 判定保留
- サンプル: 不足
- AIの観察: 使用シーン中心、商品の登場が遅い
- AIの想定反応: 低
- 統合解釈（設計）: データを継続して観察

## 9. 実装範囲と実務活用

| 項目 | コード実装 | 実際の業務 |
|---|---|---|
| Engine 01 実績評価 | 実装済み | |
| Engine 02 マルチモーダル分析 | ベンチマーク用に実装 | 実際の広告素材を分析 |
| Claude・OpenAIのブラインドベンチマーク | 実装済み | モデル比較を実施 |
| 評価結果の活用 | | 実務に活用 |
| Engine 03 統合評価 | 未実装（設計完了） | |
| 全体の統合運用の自動化 | 未完了 | |

## 10. 公開しない情報

顧客情報の保護と業務上の機密保持のため、実際の広告素材、広告実績データ、モデル別の評価結果、顧客情報、評価の閾値、ソースコードは公開しません。モデルの精度や業務改善の数値も掲載していません。
