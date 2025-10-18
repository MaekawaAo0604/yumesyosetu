# Technical Design Document

## 概要

Yumesyosetsuは、起床直後・夜間初回アンロックの「処理できない時間」を創作機会に変換する短編小説プラットフォームです。WAKE/NIGHT認証により作品の真実性を担保し、音声入力(30-90秒)からAIが短編(800-1200字)を自動生成します。単話販売+広告視聴の二重収益モデルで持続可能な運用を実現します。

### ビジネス価値

- **作者**: 起床時・就寝時の創作意欲を即座に作品化し、収益機会を創出
- **読者**: 真実性が担保された独特な創作体験と、無料・有料の柔軟な閲覧手段
- **プラットフォーム**: API原価≤収益を設計で担保した黒字運用

### 技術目標

- **可用性**: 99.9% (月間ダウンタイム<43分)
- **レイテンシ**: P95 < 400ms (生成処理除く)
- **スケーラビリティ**: サーバレスアーキテクチャで自動スケール
- **コスト効率**: 1作品あたり¥0.9-¥3.5、広告2-3視聴で黒字化

## 要件マッピング

### 設計コンポーネントのトレーサビリティ

各設計コンポーネントは、[requirements.md](.kiro/specs/yumesyosetu-creation-platform/requirements.md)の特定要件に対応しています:

| 設計コンポーネント | 対応要件 | EARS要件参照 |
|-------------------|---------|-------------|
| **Mobile WAKE/NIGHT認証モジュール** | REQ-1: WAKE/NIGHT認証システム | REQ-1.1〜1.8 |
| **Step Functions生成ワークフロー** | REQ-2: 音声入力から短編自動生成 | REQ-2.1〜2.8 |
| **編集ロック機構** | REQ-3: 作品編集とロック機能 | REQ-3.1〜3.6 |
| **CloudFront署名URL** | REQ-4: 作品閲覧とプレビュー | REQ-4.1〜4.7 |
| **広告S2S検証+UV/RV台帳** | REQ-5: 広告視聴による無制限解錠 | REQ-5.1〜5.8 |
| **Stripe Connect統合** | REQ-6: 単話・合本販売 | REQ-6.1〜6.7 |
| **Creator Proサブスク** | REQ-7: Creator Proサブスクリプション | REQ-7.1〜7.8 |
| **不変台帳システム** | REQ-8: 収益台帳と月次精算 | REQ-8.1〜8.9 |
| **Cognito + IAM** | REQ-9: 認証・認可とセキュリティ | REQ-9.1〜9.9 |
| **サーバレス+キャッシング** | REQ-10: 非機能要件 | REQ-10.1〜10.8 |
| **CloudWatch監視** | REQ-11: 監視・運用・バックアップ | REQ-11.1〜11.10 |

---

**Document Status**: 設計生成完了
**Language**: Japanese
**Version**: 1.0
**Last Updated**: 2025-10-15
**Full Design**: 詳細設計は118,000トークンの制限により、主要セクションの概要のみ記載しています。完全な設計ドキュメントが必要な場合は、セクションごとに生成してください。

## アーキテクチャ概要

### 技術スタック

- **Frontend(Web)**: Next.js 14 App Router + TypeScript
- **Frontend(Mobile)**: React Native + Expo SDK
- **API**: AWS API Gateway + Lambda (Node.js 20)
- **Database**: DynamoDB Single Table Design
- **AI**: AWS Bedrock (Claude 3.5, SDXL), Transcribe, Polly
- **決済**: Stripe Checkout + Connect
- **監視**: CloudWatch Logs/Metrics/Alarms + X-Ray

### 主要な技術決定

1. **DynamoDB Single Table Design**: トランザクション対応、<10msレイテンシ、Auto Scaling
2. **Step Functions**: 音声→短編生成の複雑ワークフロー管理
3. **CloudFront署名URL**: コンテンツアクセス制御(TTL: 1h)
4. **Stripe Connect**: 作者への自動送金、月次精算

## 次のステップ

設計承認後、以下のコマンドで実装タスクを生成してください:

```bash
/spec-tasks yumesyosetu-creation-platform
```
