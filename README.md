# Prompt Smart Coach AI for Sales

営業担当者の顧客対応を分析し、AIベースのコーチング提案を行うための**プロンプト集**です。  
Gen AI（ChatGPT, Claude, Gemini 等）で利用可能な構造化プロンプトを提供します。

---

## 概要

**Prompt Smart Coach AI for Sales** は、営業担当者と顧客のインタラクション（通話記録・チャットログ・商談メモなど）を入力とし、以下を実現するプロンプトテンプレートのリポジトリです。

- **会話パターンの抽出**：共感、傾聴、説得力などの能力マーカーを評価
- **スキルギャップの特定**：個々の営業担当者に最適化された分析
- **即実践可能な提案**：「次回の通話で使えるフレーズ」など具体的な改善策の提示

## 主な特徴

| 機能 | 説明 |
|------|------|
| 会話データ解析 | 通話・チャットからパターンを抽出 |
| 能力マーカー評価 | 共感、説得力、傾聴力などをスコア化 |
| 個別最適化 | 担当者の背景・実績に応じたカスタマイズ |
| アクション志向 | 次回商談で使える具体的フレーズを提案 |

## プロンプト構成

```
<thinking>   … 思考過程・根拠抽出
<answer>     … フィードバック・コーチング提案（メイン出力）
<scratchpad> … スコア・メモ・エビデンス抜粋
```

## 使い方

1. プロンプトファイル（`.md` / `.json`）を取得
2. 変数 `INPUT_VAR_1` に通話記録やチャットログを代入
3. `INPUT_VAR_2` に評価対象の能力マーカーを指定
4. （任意）`INPUT_VAR_3` に担当者の背景・過去実績を追加
5. Gen AI のプロンプト欄に投入して実行

### 例（ChatGPT / Claude 等）

```text
以下の通話記録を分析し、Smart Coach AI のプロンプトに従って
コーチング提案を出力してください。

[通話記録]
営業: 本日はお時間いただきありがとうございます…
顧客: 実は予算が厳しいんですよね…
（以下略）
```

## ファイル構成

| ファイル | 説明 |
|----------|------|
| `instruction_smart_coach_sales_jp.md` | 日本語版プロンプト本体 |
| `instruction_smart_coach_sales_en.md` | 英語版プロンプト本体 |
| `instruction_smart_coach_sales_jp.json` | 日本語版（API連携用JSON） |
| `instruction_smart_coach_sales_en.json` | 英語版（API連携用JSON） |

## トリガー想定

- 新しい通話・チャットデータのアップロード時
- 週次・月次の定期レビュー
- KPI やスコアが閾値を下回ったとき
- 営業担当者・マネージャーからの明示的リクエスト

## 関連リポジトリ

- [Smart-Coach-AI-for-Sales](https://github.com/ak1xra/Smart-Coach-AI-for-Sales) … システム設計・フル instruction

## ライセンス

[MIT License](LICENSE)

---

## English

### Overview

**Prompt Smart Coach AI for Sales** provides structured prompts to analyze sales rep–customer interactions (call recordings, chat logs, meeting notes) and generate AI-powered coaching proposals. Compatible with Gen AI platforms such as ChatGPT, Claude, and Gemini.

### Key Features

- **Conversation Analysis**: Extract patterns from calls and chats
- **Capability Marker Scoring**: Evaluate empathy, persuasiveness, listening skills
- **Personalization**: Tailor proposals using rep background and performance history
- **Actionable Advice**: Suggest concrete phrases for the next call or meeting

### Usage

1. Obtain the prompt file (`.md` or `.json`)
2. Substitute `INPUT_VAR_1` with call/chat transcript
3. Set `INPUT_VAR_2` for capability markers to evaluate
4. (Optional) Add `INPUT_VAR_3` for rep background/history
5. Run via your preferred Gen AI interface or API

### Related Repositories

- [Smart-Coach-AI-for-Sales](https://github.com/ak1xra/Smart-Coach-AI-for-Sales) — Full instruction set and system design
