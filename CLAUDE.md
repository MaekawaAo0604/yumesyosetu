# Yumesyosetu Project

起床直後・夜間初回アンロックの「処理できない時間」を創作機会に変換する短編小説プラットフォーム

## Active Specifications

### yumesyosetu-creation-platform
- **概要**: WAKE/NIGHT認証による真実性担保型創作プラットフォーム
- **状態**: 初期化完了 → 要件生成待ち
- **ドキュメント**: [.kiro/specs/yumesyosetu-creation-platform/](.kiro/specs/yumesyosetu-creation-platform/)
- **次のステップ**: `/spec-requirements yumesyosetu-creation-platform`

## Project Overview

**技術スタック**:
- Frontend: Next.js (Web) + React Native/Expo (Mobile)
- Backend: AWS Serverless (API Gateway + Lambda + DynamoDB)
- AI: AWS Bedrock (テキスト/画像生成)
- 決済: Stripe (MVP) → PayPay (V1)

**コア機能**:
- WAKE/NIGHT認証による投稿システム
- 音声→短編小説のAI生成 (800-1200字)
- 単話販売 + 広告収益の二重収益モデル
- Creator Pro: 挿絵生成・高品位TTS

**KPI**:
- 作者: D1 ≥45% / W1 ≥25%
- 読者: 単話CVR 1-3% / 広告完了率 ≥80% / 読了率 ≥60%
- 経済性: API原価 ≤ 収益
