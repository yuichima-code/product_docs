# Product Docs

PDMチームの戦略書・PRDをLLM対話で作成・管理するリポジトリです。

## 使い方

### 1. 規模を判定する
guides/quick_scale_checklist.md で3つの質問に答える（1分）

### 2. 戦略書を作成する（14点以上の場合）
Cursor Chatで以下を入力：
@prompts/master_prompt_strategy.md このプロンプトに従って、戦略書作成の対話を開始してください。

### 3. PRDを作成する
Cursor Chatで以下を入力：
@prompts/master_prompt_prd.md このプロンプトに従って、PRD作成の対話を開始してください。

### 4. レビュー
Pull Requestを作成してチームレビュー

## コミットメッセージ規約
- [draft]  初稿完成
- [update] フィードバック反映
- [review] レビューコメント対応
- [final]  承認版
