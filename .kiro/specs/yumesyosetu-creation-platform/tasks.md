# Implementation Plan

このドキュメントは、Yumesyosetsuプラットフォームの実装タスクを定義します。各タスクは1-3時間で完了可能なサイズに分解され、要件トレーサビリティとコード生成プロンプトを含みます。

---

## Phase 1: Infrastructure Setup

### 1.1 AWS CDKプロジェクト初期化

**要件**: REQ-11.10 (IaC管理)
**所要時間**: 1-2時間
**依存関係**: なし

**実装内容**:
- AWS CDK v2プロジェクト初期化
- TypeScript設定 (tsconfig.json, eslint, prettier)
- ディレクトリ構造: `infra/`, `services/`, `frontend/`
- 環境変数管理 (dev, staging, prod)

**コード生成プロンプト**:
```
AWS CDK v2でTypeScriptプロジェクトを初期化してください。
- cdk init app --language=typescript
- 環境ごとのStack分離 (DevStack, StagingStack, ProdStack)
- CDK Context変数で環境パラメータ管理
- README.mdにデプロイ手順を記載
```

---

### 1.2 DynamoDB Single Table作成

**要件**: REQ-8.1, REQ-9.9 (台帳、暗号化)
**所要時間**: 2-3時間
**依存関係**: 1.1

**実装内容**:
- Single Table Design定義 (PK, SK, GSI1, GSI2)
- エンティティ: users, works, entitlements, ad_impressions, ledger_entries, subscriptions, creator_credits
- KMS暗号化有効化
- Point-in-Time Recovery有効化 (35日間)
- Auto Scaling設定 (read/write capacity)

**Key設計**:
```
users:          PK=USER#{userId}, SK=PROFILE
works:          PK=WORK#{workSku}, SK=METADATA
entitlements:   PK=USER#{userId}, SK=ENT#{workSku}
ad_impressions: PK=AD#{impressionId}, SK=IMPRESSION
ledger_entries: PK=LEDGER#{timestamp}, SK=ENTRY#{entryId}
subscriptions:  PK=USER#{userId}, SK=SUB#{planSku}
creator_credits: PK=USER#{userId}, SK=CREDIT#{type}

GSI1: worksByAuthor    (PK=AUTHOR#{userId}, SK=CREATED#{timestamp})
GSI2: entitlementsByWork (PK=WORK#{workSku}, SK=USER#{userId})
```

**コード生成プロンプト**:
```
AWS CDKでDynamoDB Single Table Designを実装してください。
- テーブル名: yumesyosetu-main
- Billing Mode: PAY_PER_REQUEST
- Encryption: AWS_MANAGED (KMS)
- Point-in-Time Recovery: 有効
- GSI1, GSI2定義
- TypeScript型定義ファイル (types/dynamodb.ts)
```

---

### 1.3 Cognito User Pool設定

**要件**: REQ-9.1 (JWT認証)
**所要時間**: 1-2時間
**依存関係**: 1.1

**実装内容**:
- User Pool作成 (email/password認証)
- JWT設定 (access token TTL: 1h, refresh token TTL: 30d)
- User Pool Client (Web, Mobile)
- Pre-signup Lambda trigger (利用規約同意チェック)
- Password Policy (最小8文字、大文字・小文字・数字)

**コード生成プロンプト**:
```
AWS CDKでCognito User Poolを作成してください。
- Pool名: yumesyosetu-users
- Sign-in: EMAIL
- MFA: OPTIONAL (TOTP)
- Password Policy: 最小8文字、複雑度中
- Lambda Triggers: PreSignUp (利用規約同意検証)
- User Pool Client: web-client, mobile-client
```

---

### 1.4 S3 Bucket作成

**要件**: REQ-2.1, REQ-11.8 (音声保存、バージョニング)
**所要時間**: 1時間
**依存関係**: 1.1

**実装内容**:
- 3つのBucket: audio-uploads, content-storage, generated-assets
- Versioning有効化 (誤削除対策)
- Lifecycle Policy (audio-uploads: 30日後削除)
- CORS設定 (frontend直接アップロード)
- Encryption: AES-256

**コード生成プロンプト**:
```
AWS CDKで3つのS3 Bucketを作成してください。
1. audio-uploads: 音声ファイル一時保存 (30日後自動削除)
2. content-storage: 作品本文HTML (Versioning有効)
3. generated-assets: TTS音声、挿絵 (Versioning有効)
- すべてEncryption: S3_MANAGED
- Public Access: BLOCK_ALL
- CORS: フロントエンドドメインからのPUT許可
```

---

### 1.5 CloudFront Distribution設定

**要件**: REQ-4.5, REQ-9.6 (署名URL、コンテンツ配信)
**所要時間**: 2時間
**依存関係**: 1.4

**実装内容**:
- CloudFront Distribution (origin: S3 content-storage, generated-assets)
- Signed URL設定 (TTL: 1h)
- Cache Policy (max-age: 3600s)
- OAC (Origin Access Control) でS3直接アクセス防止
- Custom Error Response (403→401 redirect)

**コード生成プロンプト**:
```
AWS CDKでCloudFront Distributionを作成してください。
- Origins: content-storage, generated-assets
- Signed URLsでアクセス制御 (Key Group作成)
- Cache Behavior: CachingOptimized
- Viewer Protocol Policy: REDIRECT_TO_HTTPS
- Lambda@Edge: URLトークン検証 (オプション)
- TypeScript Utility: generateSignedUrl(resourcePath, expiresIn)
```

---

### 1.6 API Gateway + Lambda基盤

**要件**: REQ-9.2 (JWT検証)
**所要時間**: 2時間
**依存関係**: 1.3

**実装内容**:
- REST API Gateway作成
- Lambda Authorizer (JWT検証)
- CORS設定
- API Key + Usage Plan (rate limiting)
- Lambda Layer (共通依存関係: zod, aws-sdk)

**コード生成プロンプト**:
```
AWS CDKでAPI Gateway + Lambda認証基盤を作成してください。
- API名: yumesyosetu-api
- Lambda Authorizer: Cognito JWT検証
- CORS: フロントエンドドメイン許可
- Rate Limiting: 100 req/sec per IP
- Lambda Layer: node_modules共通化
- TypeScript Middleware: authMiddleware(event, context)
```

---

### 1.7 Step Functions定義

**要件**: REQ-2.8 (非同期ワークフロー)
**所要時間**: 2-3時間
**依存関係**: 1.4

**実装内容**:
- State Machine: AudioToStoryWorkflow
- States: TranscribeAudio → GenerateStory → ContentModeration → GenerateTTS → [Optional]GenerateIllustration → SaveWork → NotifyCompletion
- Error Handling: Retry (maxAttempts: 3, backoff)
- Catch States: 失敗時はpartial result保存

**State Machine JSON** (疑似コード):
```json
{
  "StartAt": "TranscribeAudio",
  "States": {
    "TranscribeAudio": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:TranscribeFunction",
      "Retry": [{"ErrorEquals": ["States.ALL"], "MaxAttempts": 3}],
      "Next": "GenerateStory"
    },
    "GenerateStory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:BedrockStoryFunction",
      "Next": "ContentModeration"
    },
    "ContentModeration": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:ModerationFunction",
      "Next": "GenerateTTS"
    },
    "GenerateTTS": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:PollyFunction",
      "Next": "CheckIllustration"
    },
    "CheckIllustration": {
      "Type": "Choice",
      "Choices": [
        {"Variable": "$.needsIllustration", "BooleanEquals": true, "Next": "GenerateIllustration"}
      ],
      "Default": "SaveWork"
    },
    "GenerateIllustration": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:BedrockImageFunction",
      "Next": "SaveWork"
    },
    "SaveWork": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:SaveWorkFunction",
      "Next": "NotifyCompletion"
    },
    "NotifyCompletion": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:NotifyFunction",
      "End": true
    }
  }
}
```

**コード生成プロンプト**:
```
AWS CDKでStep Functionsを定義してください。
- State Machine名: AudioToStoryWorkflow
- 各StateのLambda関数スタブ作成
- Error Handling: Retry, Catch
- Input: {audioS3Url, userId, workSku}
- Output: {workSku, status, generatedAssets}
- CloudWatch Logs統合
```

---

### 1.8 EventBridge Rules設定

**要件**: REQ-8.6 (月次精算)
**所要時間**: 1時間
**依存関係**: 1.1

**実装内容**:
- Rule: MonthlySettlement (毎月1日 09:00 JST)
- Target: MonthlySettlementLambda
- Rule: DailyAdRevenue (毎日 01:00 JST)

**コード生成プロンプト**:
```
AWS CDKでEventBridge Rulesを作成してください。
1. MonthlySettlement: cron(0 0 1 * ? *) JST
2. DailyAdRevenue: cron(0 16 * * ? *) UTC (JST 01:00)
- Target Lambda関数スタブ作成
- Dead Letter Queue (SQS) 設定
```

---

### 1.9 Secrets Manager設定

**要件**: REQ-9.8 (機密情報管理)
**所要時間**: 1時間
**依存関係**: 1.1

**実装内容**:
- Secrets: STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, BEDROCK_API_KEY (オプション)
- IAM Policy: Lambda実行ロールにGetSecretValue権限
- Rotation Policy (90日)

**コード生成プロンプト**:
```
AWS CDKでSecrets Managerを設定してください。
- Secret名: yumesyosetu/stripe-keys
- Key-Value: {secretKey, webhookSecret}
- Rotation: 90日ごとに通知
- Lambda Utility: getSecret(secretName)
```

---

### 1.10 CloudWatch Alarms設定

**要件**: REQ-11.2 (5xx率、レイテンシ監視)
**所要時間**: 1-2時間
**依存関係**: 1.6

**実装内容**:
- Alarm: API5xxRate > 1% (評価期間: 5分)
- Alarm: P95Latency > 500ms
- Alarm: MonthlyCost > ¥100,000
- SNS Topic: ops-alerts

**コード生成プロンプト**:
```
AWS CDKでCloudWatch Alarmsを作成してください。
- Metric: API Gateway 5xxError (Threshold: 1%)
- Metric: Lambda Duration P95 (Threshold: 500ms)
- Metric: EstimatedCharges (Threshold: 100000 JPY)
- Action: SNS Topic (Email通知)
```

---

## Phase 2: Core Backend Services

### 2.1 CaptureService: POST /capture/open

**要件**: REQ-1.1〜1.8 (WAKE/NIGHT認証)
**所要時間**: 3時間
**依存関係**: 1.2, 1.3, 1.6

**実装内容**:
- Lambda関数: CaptureOpenHandler
- 入力検証 (zod schema)
- WAKE認証ロジック: アラーム解除後10分判定
- NIGHT認証ロジック: 21:00-11:00 + 90分非操作 + 環境変化シグナル
- スコア計算 (0-100)
- proof object生成 {type, score, signals, windowTtlSec}

**NIGHT認証ロジック疑似コード**:
```typescript
interface NightSignals {
  chargerUnplugged: boolean;
  postureChanged: boolean;
  lightIncreased: boolean;
  dndDisabled: boolean;
  firstBootAfterRestart: boolean;
}

function calculateNightScore(
  inactiveMinutes: number,
  signals: NightSignals,
  currentHour: number
): number {
  let score = 0;

  // 非操作時間 (0-40点)
  if (inactiveMinutes >= 90) score += Math.min(40, (inactiveMinutes - 90) / 3);

  // 環境変化シグナル (各8点、最大40点)
  const signalCount = Object.values(signals).filter(Boolean).length;
  score += signalCount * 8;

  // 時間帯適合度 (0-20点)
  if (currentHour >= 21 || currentHour <= 6) score += 20;
  else if (currentHour <= 11) score += 10;

  return Math.min(100, score);
}
```

**コード生成プロンプト**:
```
POST /capture/open APIを実装してください。
- Lambda Handler: services/capture/open.ts
- Zod Schema: {signals: NightSignals, timestamp, deviceId}
- WAKE/NIGHT判定ロジック
- Proof生成: {type, score, signals, windowTtlSec: 600}
- DynamoDB: capturesテーブルに記録
- Response: {allowed: boolean, proof: Proof, windowExpiresAt: ISO8601}
```

---

### 2.2 CaptureService: POST /capture/submit

**要件**: REQ-1.4 (ペースト無効化), REQ-2.1 (音声受付)
**所要時間**: 2時間
**依存関係**: 2.1

**実装内容**:
- Lambda関数: CaptureSubmitHandler
- ウィンドウ有効期限検証 (10分以内)
- 音声ファイルアップロード (S3 Presigned URL生成)
- 長さ検証 (30-90秒)
- Step Functions起動 (AudioToStoryWorkflow)

**コード生成プロンプト**:
```
POST /capture/submit APIを実装してください。
- 入力: {captureId, audioUrl} (S3 Presigned URLから直接アップロード済み)
- Window有効期限検証
- 音声長さ検証 (ffprobe or MediaInfo)
- Step Functions起動: startExecution(AudioToStoryWorkflow)
- Response: {executionArn, workSku, status: 'processing'}
```

---

### 2.3 WorkService: GET /works/:workSku

**要件**: REQ-4.1〜4.7 (プレビュー、全文表示)
**所要時間**: 2-3時間
**依存関係**: 1.2, 1.5

**実装内容**:
- Lambda関数: GetWorkHandler
- 権限検証 (EntitlementService呼び出し)
- プレビュー生成 (15% or 600字)
- CloudFront署名URL生成 (audio, illustration)
- 朗読音声プレビュー (30-45秒)

**プレビューロジック**:
```typescript
function generatePreview(fullText: string): string {
  const charLimit = 600;
  const percentLimit = Math.floor(fullText.length * 0.15);
  const previewLength = Math.max(charLimit, percentLimit);
  return fullText.substring(0, previewLength) + "...";
}
```

**コード生成プロンプト**:
```
GET /works/:workSku APIを実装してください。
- DynamoDB Query: WORK#{workSku}
- EntitlementService.check(userId, workSku)
- If canReadFull=false: preview生成
- CloudFront署名URL生成: generateSignedUrl(audioPath, 3600)
- Response: {work: Work, canReadFull, preview?, signedUrls}
```

---

### 2.4 WorkService: PATCH /works/:workSku

**要件**: REQ-3.1〜3.6 (編集ロック)
**所要時間**: 2時間
**依存関係**: 2.3

**実装内容**:
- Lambda関数: UpdateWorkHandler
- 初稿保存: lockedAt記録
- 10分経過後: 本文編集拒否、誤字修正のみ許可
- 差分ログ記録 (DynamoDB: work_edits table)
- 変更履歴API (GET /works/:workSku/history)

**編集ロックロジック**:
```typescript
function canEdit(work: Work, now: Date): {allowed: boolean, reason?: string} {
  if (!work.lockedAt) return {allowed: true};

  const minutesSinceLock = (now.getTime() - new Date(work.lockedAt).getTime()) / 60000;

  if (minutesSinceLock < 10) {
    return {allowed: true};
  } else {
    return {allowed: false, reason: '10分経過後は誤字修正のみ可能です'};
  }
}
```

**コード生成プロンプト**:
```
PATCH /works/:workSku APIを実装してください。
- 入力: {body?, title?, tags?}
- lockedAt検証: 10分以内のみ本文編集許可
- 差分計算: diff-match-patch
- work_editsテーブルに記録: {workSku, timestamp, diff, fieldName}
- Response: {work: Work, editAllowed: boolean}
```

---

### 2.5 EntitlementService: GET /entitlements/me

**要件**: REQ-4.5 (権限検証)
**所要時間**: 2時間
**依存関係**: 1.2

**実装内容**:
- Lambda関数: GetEntitlementsHandler
- DynamoDB Query: PK=USER#{userId}, SK begins_with ENT#
- 有効期限チェック (expiresAt > now or expiresAt=null)
- Response: {entitlements: [{workSku, expiresAt, type}]}

**コード生成プロンプト**:
```
GET /entitlements/me APIを実装してください。
- DynamoDB Query: USER#{userId} + SK begins_with ENT#
- Filter: expiresAt > now OR expiresAt IS NULL
- Response: {entitlements: Entitlement[]}
- Utility: hasEntitlement(userId, workSku): boolean
```

---

### 2.6 EntitlementService: POST /entitlements/grant

**要件**: REQ-5.2, REQ-6.2 (権限付与)
**所要時間**: 1-2時間
**依存関係**: 2.5

**実装内容**:
- Lambda関数: GrantEntitlementHandler
- 入力: {userId, workSku, type: 'ad' | 'purchase', expiresAt?}
- DynamoDB PutItem: {PK: USER#{userId}, SK: ENT#{workSku}, type, expiresAt, grantedAt}
- Idempotency: 重複チェック

**コード生成プロンプト**:
```
POST /entitlements/grant APIを実装してください (内部API)。
- 入力: {userId, workSku, type, expiresAt}
- DynamoDB PutItem: entitlement record
- Idempotency: Conditional Expression (attribute_not_exists)
- Response: {entitlement: Entitlement}
```

---

### 2.7 AdService: POST /ad/reward

**要件**: REQ-5.1〜5.8 (広告視聴、UV/RV)
**所要時間**: 3時間
**依存関係**: 2.6, 1.2

**実装内容**:
- Lambda関数: AdRewardHandler
- S2S Postback検証 (HMAC署名)
- IVT判定 (AWS WAF連携、異常パターン検知)
- UV/RV判定: 同一userId×workSku×日付で初回ならisUV=true
- 24h権利付与 (EntitlementService.grant)
- 台帳記録 (ledger_entries)

**UV/RV判定ロジック**:
```typescript
async function isUniqueView(userId: string, workSku: string, date: string): Promise<boolean> {
  const result = await dynamodb.query({
    TableName: 'yumesyosetu-main',
    KeyConditionExpression: 'PK = :pk AND begins_with(SK, :sk)',
    FilterExpression: 'viewDate = :date',
    ExpressionAttributeValues: {
      ':pk': `AD#${userId}`,
      ':sk': `VIEW#${workSku}`,
      ':date': date
    }
  });
  return result.Items.length === 0;
}
```

**コード生成プロンプト**:
```
POST /ad/reward APIを実装してください。
- 入力: {impressionId, userId, workSku, adNetwork, revenueJPY, signature}
- HMAC検証: verifySignature(impressionId + userId + ..., SECRET)
- UV/RV判定: isUniqueView()
- EntitlementService.grant({userId, workSku, type: 'ad', expiresAt: now+24h})
- ledger_entries記録: {type: 'ad_view_share', isUV, revenueJPY}
- Response: {entitlement: Entitlement, isUV: boolean}
```

---

### 2.8 AdService: IVT Detection

**要件**: REQ-5.7, REQ-11.4 (IVT検知)
**所要時間**: 2時間
**依存関係**: 2.7

**実装内容**:
- Lambda@Edge or WAF Rule
- 異常パターン検知: 同一IPから1分間に10回以上
- User-Agent検証、Referrer検証
- ad_impressions.status='ivt'記録

**コード生成プロンプト**:
```
IVT検知ロジックを実装してください。
- Lambda@Edge: ViewerRequest時にIPアドレス、User-Agent検証
- DynamoDB: ad_rate_limits table (PK=IP#{ip}, SK=TIMESTAMP#{ts})
- 1分間10回超過でBlock
- CloudWatch Metrics: IVTRateMetric
```

---

### 2.9 PaymentService: POST /payment/checkout

**要件**: REQ-6.1 (単話購入)
**所要時間**: 2時間
**依存関係**: 1.9

**実装内容**:
- Lambda関数: CreateCheckoutHandler
- Stripe Checkout Session作成
- Metadata: {userId, workSku, type: 'single'}
- Success URL, Cancel URL

**コード生成プロンプト**:
```
POST /payment/checkout APIを実装してください。
- Stripe Checkout Session作成
- Line Items: {price: WORK_PRICE (¥120-180), quantity: 1}
- Metadata: {userId, workSku, type: 'single'}
- Success URL: /works/{workSku}?purchased=true
- Response: {sessionId, checkoutUrl}
```

---

### 2.10 PaymentService: POST /webhooks/stripe

**要件**: REQ-6.2, REQ-6.4 (決済完了、返金)
**所要時間**: 2-3時間
**依存関係**: 2.9, 2.6

**実装内容**:
- Lambda関数: StripeWebhookHandler
- Event: checkout.session.completed → EntitlementService.grant
- Event: charge.refunded → 逆仕訳 + Entitlement削除
- 署名検証 (Stripe-Signature Header)

**コード生成プロンプト**:
```
POST /webhooks/stripe APIを実装してください。
- 署名検証: stripe.webhooks.constructEvent(body, signature, SECRET)
- Event Handler:
  - checkout.session.completed: EntitlementService.grant(永続権限)
  - charge.refunded: 逆仕訳 + DELETE entitlement
- Idempotency: event.id重複チェック
- Response: {received: true}
```

---

### 2.11 PaymentService: Creator Pro Subscription

**要件**: REQ-7.1〜7.8 (サブスク)
**所要時間**: 2時間
**依存関係**: 2.9

**実装内容**:
- Stripe Billing Subscription作成
- Plan: CREATOR-PRO (¥980/月)
- Webhook: customer.subscription.created/updated/deleted
- subscriptionsテーブル更新

**コード生成プロンプト**:
```
Creator Pro Subscriptionを実装してください。
- POST /payment/subscribe: Stripe Subscription作成
- Plan: price_xxx (¥980/月)
- Webhook Handler: subscription status同期
- subscriptionsテーブル: {userId, planSku, status, currentPeriodEnd}
- GET /creator/status: Pro加入状態返却
```

---

### 2.12 LedgerService: POST /ledger/entry

**要件**: REQ-8.1〜8.5 (不変台帳)
**所要時間**: 2時間
**依存関係**: 1.2

**実装内容**:
- Lambda関数: CreateLedgerEntryHandler (内部API)
- 入力: {type, userId, workSku?, amountJPY, metadata}
- DynamoDB PutItem: {PK: LEDGER#{timestamp}, SK: ENTRY#{entryId}, type, ...}
- 不変性: update/delete禁止 (IAM Policy)

**台帳エントリ例**:
```typescript
interface LedgerEntry {
  PK: string;              // LEDGER#{timestamp}
  SK: string;              // ENTRY#{uuid}
  type: 'ad_view_share' | 'sale_single' | 'pro_fee' | 'refund' | 'adjustment';
  userId: string;          // 作者ID
  workSku?: string;
  amountJPY: number;       // 負数=支出、正数=収入
  isUV?: boolean;          // 広告のみ
  revenueJPY?: number;     // 推定広告収益
  createdAt: string;       // ISO8601
  metadata: object;
}
```

**コード生成プロンプト**:
```
POST /ledger/entry APIを実装してください (内部API)。
- Zod Schema: LedgerEntry
- DynamoDB PutItem: ledger_entries
- Append-only: IAM PolicyでUpdate/Delete禁止
- GET /ledger/entries: 集計API (userId, dateRange)
- Response: {entry: LedgerEntry}
```

---

### 2.13 LedgerService: 月次精算Lambda

**要件**: REQ-8.6〜8.8 (月次締め)
**所要時間**: 3時間
**依存関係**: 2.12, 2.9

**実装内容**:
- Lambda関数: MonthlySettlementHandler (EventBridge起動)
- ledger_entries集計 (前月分)
- ユーザーごとの支払額算出 (最低額¥1,000)
- Stripe Connect Transfer実行 (72h保留期間)
- 明細CSV/PDF生成 (S3保存)

**精算ロジック**:
```typescript
async function calculateMonthlyPayout(userId: string, month: string): Promise<number> {
  const entries = await queryLedgerEntries(userId, month);

  let total = 0;
  for (const entry of entries) {
    if (entry.type === 'ad_view_share') {
      // 広告収益: A_d × (UV + α×RV) × 作者率
      total += entry.amountJPY * 0.85;
    } else if (entry.type === 'sale_single') {
      // 単話販売: (売価 - 手数料) × 作者率
      total += (entry.amountJPY - entry.amountJPY * 0.03) * 0.85; // Stripe手数料3%
    } else if (entry.type === 'refund') {
      total += entry.amountJPY; // 負数
    }
  }

  return total >= 1000 ? total : 0; // 最低額チェック
}
```

**コード生成プロンプト**:
```
月次精算Lambdaを実装してください。
- EventBridge Trigger: 毎月1日 09:00 JST
- ledger_entries集計: 前月 (JST基準)
- ユーザーごとの支払額算出
- If payoutAmount >= ¥1,000: Stripe Connect Transfer
- 明細生成: CSV (userId, workSku, type, amountJPY)
- S3保存: settlement-reports/{month}/{userId}.csv
- Email通知: 精算完了通知
```

---

### 2.14 LedgerService: 広告収益分配

**要件**: REQ-8.3, REQ-8.4 (UV/RV分配)
**所要時間**: 2-3時間
**依存関係**: 2.12

**実装内容**:
- Lambda関数: DailyAdRevenueHandler (EventBridge起動)
- 日次広告収益R_d取得 (S2Sポストバック集計)
- UV/RV集計: ΣUV + α×ΣRV
- 広告単価A_d計算
- 作品ごとの取り分E_{s,d}計算 → ledger_entries記録

**分配ロジック**:
```typescript
async function distributeAdRevenue(date: string, alpha: number = 0): Promise<void> {
  // 日次広告収益取得
  const R_d = await getAdNetworkRevenue(date);

  // UV/RV集計
  const impressions = await queryAdImpressions(date);
  const sumUV = impressions.filter(i => i.isUV).length;
  const sumRV = impressions.filter(i => !i.isUV).length;

  // 広告単価
  const A_d = R_d / (sumUV + alpha * sumRV);

  // 作品ごとの取り分
  const workStats = groupBy(impressions, 'workSku');
  for (const [workSku, imps] of Object.entries(workStats)) {
    const UV_s = imps.filter(i => i.isUV).length;
    const RV_s = imps.filter(i => !i.isUV).length;
    const E_s_d = 0.85 * A_d * (UV_s + alpha * RV_s); // 作者率85%

    await createLedgerEntry({
      type: 'ad_view_share',
      userId: workStats[workSku].authorId,
      workSku,
      amountJPY: E_s_d,
      metadata: {date, UV_s, RV_s, A_d}
    });
  }
}
```

**コード生成プロンプト**:
```
日次広告収益分配Lambdaを実装してください。
- EventBridge Trigger: 毎日 01:00 JST
- ad_impressions集計: 前日分 (isUV=true/false)
- 広告収益API連携 (モック: ¥50,000/日)
- 分配ロジック: E_{s,d} = 85% × A_d × (UV_s + α×RV_s)
- ledger_entries記録
- CloudWatch Metrics: DailyRevenue, AvgAdPrice
```

---

### 2.15 AnalyticsService: イベント記録

**要件**: REQ-13.1 (分析イベント)
**所要時間**: 2時間
**依存関係**: 1.2

**実装内容**:
- Lambda関数: TrackEventHandler
- イベント: capture.open, work.publish, read.unlock, read.qualified, ad.viewed, purchase.completed
- DynamoDB: analytics_eventsテーブル
- または Amazon Kinesis Firehose → S3

**コード生成プロンプト**:
```
POST /analytics/track APIを実装してください。
- 入力: {eventName, userId, properties, timestamp}
- Events: capture.open, work.publish, read.unlock, ad.viewed{isUV}, purchase.completed
- DynamoDB or Kinesis Firehose
- GET /analytics/metrics: 集計API (D1/W1リテンション)
```

---

### 2.16 CreatorService: GET /creator/status

**要件**: REQ-8.9 (Creator状態取得)
**所要時間**: 1-2時間
**依存関係**: 2.11, 2.12

**実装内容**:
- Lambda関数: GetCreatorStatusHandler
- Creator Pro加入状態
- 残クレジット (creator_credits)
- 累積収益 (ledger_entries集計)
- 次回精算日

**コード生成プロンプト**:
```
GET /creator/status APIを実装してください。
- subscriptions Query: userId + SUB#CREATOR-PRO
- creator_credits Query: 残クレジット
- ledger_entries集計: 累積収益 (今月分)
- Response: {isProUser, creditsRemaining, totalEarnings, nextSettlementDate}
```

---

### 2.17 IllustrationService: POST /work/illustration

**要件**: REQ-2.6, REQ-7.3 (挿絵生成)
**所要時間**: 2時間
**依存関係**: 2.16

**実装内容**:
- Lambda関数: GenerateIllustrationHandler
- クレジット確認 (creator_credits)
- Bedrock SDXL呼び出し
- S3保存 (generated-assets)
- クレジット消費

**コード生成プロンプト**:
```
POST /work/illustration APIを実装してください。
- 入力: {workSku, prompt, style: 'watercolor' | 'anime' | 'realistic'}
- creator_credits検証: 残≥1
- Bedrock SDXL: 512x512 or 1024x1024
- S3保存: generated-assets/{workSku}/illustration.png
- creator_credits.used += 1
- Response: {url, thumbUrl, style, status: 'completed'}
```

---

### 2.18 TTSService: POST /work/tts

**要件**: REQ-2.5, REQ-7.6 (TTS生成)
**所要時間**: 1-2時間
**依存関係**: 2.3

**実装内容**:
- Lambda関数: GenerateTTSHandler
- AWS Polly Neural TTS (標準 or 高品質)
- S3保存 (generated-assets)
- プレビュー生成 (30-45秒)

**コード生成プロンプト**:
```
POST /work/tts APIを実装してください。
- 入力: {workSku, text, voice: 'standard' | 'premium'}
- Polly Neural TTS: 日本語 (Takumi/Kazuha)
- S3保存: generated-assets/{workSku}/audio.mp3
- Preview生成: 最初30-45秒切り出し
- Response: {audioUrl, previewUrl, duration}
```

---

## Phase 3: Frontend Implementation

### 3.1 React Native: プロジェクト初期化

**要件**: REQ-12.3 (iOS/Android対応)
**所要時間**: 1-2時間
**依存関係**: なし

**実装内容**:
- Expo CLI初期化
- TypeScript設定
- ディレクトリ構造: `src/screens/`, `src/components/`, `src/services/`
- Navigation: React Navigation
- State Management: Zustand or Redux Toolkit

**コード生成プロンプト**:
```
Expo + TypeScriptプロジェクトを初期化してください。
- expo init yumesyosetu-mobile --template expo-template-blank-typescript
- React Navigation: Stack, Tab Navigator
- Zustand: グローバルState
- Axios: API Client
- README.md: セットアップ手順
```

---

### 3.2 React Native: センサーAPI統合

**要件**: REQ-1.2 (NIGHT環境変化シグナル)
**所要時間**: 3時間
**依存関係**: 3.1

**実装内容**:
- Expo Battery API: 充電状態監視
- Expo Sensors (Accelerometer): 姿勢変化検出
- Expo Sensors (LightSensor): 光量変化検出
- AppState API: 非操作期間計測
- Notifications API: アラーム解除検出 (WAKE)

**センサー統合例**:
```typescript
import * as Battery from 'expo-battery';
import { Accelerometer, LightSensor } from 'expo-sensors';
import { AppState } from 'react-native';

async function detectNightSignals(): Promise<NightSignals> {
  const [batteryState, accelData, lightLevel] = await Promise.all([
    Battery.getBatteryStateAsync(),
    Accelerometer.getPermissionsAsync(),
    LightSensor.getPermissionsAsync()
  ]);

  return {
    chargerUnplugged: batteryState === Battery.BatteryState.UNPLUGGED,
    postureChanged: detectPostureChange(accelData),
    lightIncreased: detectLightIncrease(lightLevel),
    dndDisabled: false, // プラットフォーム制限
    firstBootAfterRestart: false // 実装困難
  };
}
```

**コード生成プロンプト**:
```
Expo SDKセンサーAPIを統合してください。
- src/services/sensors.ts: センサー統合ロジック
- Battery: Charging状態監視
- Accelerometer: 姿勢変化 (magnitude > threshold)
- LightSensor: 光量変化 (lux delta > 50)
- AppState: 非操作期間 (lastActiveTime - now)
- Hook: useSensorData(): NightSignals
```

---

### 3.3 React Native: WAKE/NIGHT認証UI

**要件**: REQ-1.1, REQ-1.7 (認証UI、バッジ)
**所要時間**: 3時間
**依存関係**: 3.2

**実装内容**:
- CaptureScreen: 認証ステータス表示
- スコア表示 (起床認証 83/100)
- ツールチップ: 根拠シグナル詳細
- 投稿ウィンドウカウントダウン (10分)
- POST /capture/open API呼び出し

**コード生成プロンプト**:
```
WAKE/NIGHT認証UIを実装してください。
- src/screens/CaptureScreen.tsx
- useSensorData() → POST /capture/open
- Response: {allowed, proof:{type, score, signals}, windowExpiresAt}
- UI: スコアバッジ (CircularProgress), 根拠シグナル (Tooltip)
- Timer: windowExpiresAtまでのカウントダウン
- Navigation: 許可→VoiceRecordScreen
```

---

### 3.4 React Native: 音声録音UI

**要件**: REQ-2.1 (30-90秒録音)
**所要時間**: 2時間
**依存関係**: 3.3

**実装内容**:
- Expo AV: Audio録音
- 30-90秒制限 (タイマー表示)
- S3 Presigned URL取得 → 直接アップロード
- POST /capture/submit API呼び出し

**コード生成プロンプト**:
```
音声録音UIを実装してください。
- src/screens/VoiceRecordScreen.tsx
- Expo AV: Audio.Recording
- Timer: 30秒未満=録音継続、90秒到達=自動停止
- Upload: GET /upload/presigned → S3 PutObject
- POST /capture/submit: {captureId, audioUrl}
- Navigation: GeneratingScreen (ローディング)
```

---

### 3.5 React Native: 作品生成中UI

**要件**: REQ-2.8 (ステータス追跡)
**所要時間**: 2時間
**依存関係**: 3.4

**実装内容**:
- GeneratingScreen: Step Functionsステータスポーリング
- GET /works/:workSku/status API
- Progress Indicator (Transcribing → Generating → Moderating → Saving)

**コード生成プロンプト**:
```
作品生成中UIを実装してください。
- src/screens/GeneratingScreen.tsx
- Polling: GET /works/{workSku}/status (5秒間隔)
- ProgressSteps: Transcribing (25%) → Generating (50%) → Saving (100%)
- Complete: Navigation→WorkDetailScreen
- Error: Retry Button
```

---

### 3.6 React Native: 作品詳細画面

**要件**: REQ-3.2, REQ-4.1 (編集、閲覧)
**所要時間**: 3時間
**依存関係**: 3.5

**実装内容**:
- WorkDetailScreen: 作品表示
- 編集ボタン (10分以内のみ有効)
- プレビュー/全文切り替え
- CloudFront署名URL経由で音声再生

**コード生成プロンプト**:
```
作品詳細画面を実装してください。
- src/screens/WorkDetailScreen.tsx
- GET /works/{workSku}
- If canReadFull=false: preview表示 + 解錠ボタン
- If lockedAt<10min: 編集ボタン有効
- Audio Player: Expo AV (署名URL)
- Illustration: Image (署名URL)
```

---

### 3.7 React Native: 編集画面

**要件**: REQ-3.1〜3.3 (編集、ロック)
**所要時間**: 2時間
**依存関係**: 3.6

**実装内容**:
- EditWorkScreen: TextInput (title, body, tags)
- 10分経過チェック → 本文編集無効化
- PATCH /works/:workSku API

**コード生成プロンプト**:
```
編集画面を実装してください。
- src/screens/EditWorkScreen.tsx
- TextInput: title (最大50字), body (最大1200字), tags
- 10分経過チェック: lockedAt計算
- If locked: body無効化 + 警告メッセージ
- PATCH /works/{workSku}: {title, body, tags}
- Navigation: 保存→WorkDetailScreen
```

---

### 3.8 Next.js: プロジェクト初期化

**要件**: REQ-10.4 (SSR)
**所要時間**: 1-2時間
**依存関係**: なし

**実装内容**:
- Next.js 14 App Router初期化
- TypeScript設定
- Tailwind CSS
- ディレクトリ構造: `app/`, `components/`, `lib/`

**コード生成プロンプト**:
```
Next.js 14 App Router + TypeScriptプロジェクトを初期化してください。
- npx create-next-app@latest yumesyosetu-web --typescript --tailwind --app
- ESLint, Prettier
- Shadcn UI: Button, Card, Dialog components
- lib/api.ts: API Client (fetch wrapper)
```

---

### 3.9 Next.js: 作品詳細ページ (SSR)

**要件**: REQ-4.1〜4.7 (プレビュー、解錠)
**所要時間**: 3時間
**依存関係**: 3.8

**実装内容**:
- `app/works/[workSku]/page.tsx`
- Server Component: GET /works/:workSku (SSR)
- プレビュー表示 (15% or 600字)
- 解錠UI: 単話購入 / 広告視聴 / 合本
- CloudFront署名URL経由で音声・挿絵表示

**SSR実装例**:
```typescript
// app/works/[workSku]/page.tsx
export default async function WorkPage({params}: {params: {workSku: string}}) {
  const work = await fetch(`${API_URL}/works/${params.workSku}`, {
    next: {revalidate: 3600} // ISR: 1時間キャッシュ
  }).then(r => r.json());

  return (
    <div>
      <h1>{work.title}</h1>
      {work.canReadFull ? (
        <div dangerouslySetInnerHTML={{__html: work.body}} />
      ) : (
        <>
          <div>{work.preview}</div>
          <UnlockButtons workSku={work.sku} />
        </>
      )}
    </div>
  );
}
```

**コード生成プロンプト**:
```
Next.js作品詳細ページを実装してください (SSR)。
- app/works/[workSku]/page.tsx: Server Component
- fetch: GET /works/{workSku} (with revalidate: 3600)
- If canReadFull=true: 全文表示
- If canReadFull=false: preview + UnlockButtons Component
- UnlockButtons: 単話購入 / 広告視聴 / 合本
- Audio Player: <audio src={signedUrl} controls />
```

---

### 3.10 Next.js: 解錠UI (Client Component)

**要件**: REQ-5.1, REQ-6.1 (広告視聴、単話購入)
**所要時間**: 3時間
**依存関係**: 3.9

**実装内容**:
- UnlockButtons Component (Client Component)
- 単話購入: POST /payment/checkout → Stripe Checkout redirect
- 広告視聴: 広告SDK初期化 → POST /ad/reward

**コード生成プロンプト**:
```
解錠UI Componentを実装してください (Client Component)。
- components/UnlockButtons.tsx: 'use client'
- Button: 単話購入 (¥120) → POST /payment/checkout → redirect
- Button: 広告を見て読む → 広告SDK (Google AdMob) → POST /ad/reward
- 48時間以内: 広告ボタン非表示 (latestNoAds=true)
- 購入成功: revalidatePath() → 全文表示
```

---

### 3.11 Next.js: 作者ダッシュボード

**要件**: REQ-8.9, REQ-13.1 (Creator状態、分析)
**所要時間**: 3時間
**依存関係**: 3.8

**実装内容**:
- `app/creator/dashboard/page.tsx`
- GET /creator/status: Pro状態、残クレジット、累積収益
- GET /analytics/metrics: D1/W1リテンション、読了率
- Chart.js or Recharts: グラフ表示

**コード生成プロンプト**:
```
作者ダッシュボードを実装してください。
- app/creator/dashboard/page.tsx
- GET /creator/status: {isProUser, creditsRemaining, totalEarnings}
- GET /analytics/metrics: {d1Retention, w1Retention, readCompletionRate}
- UI: KPIカード (収益、リテンション)、グラフ (日次収益推移)
- Recharts: LineChart (日次収益)
```

---

### 3.12 Next.js: 収益明細ページ

**要件**: REQ-8.8 (明細ダウンロード)
**所要時間**: 2時間
**依存関係**: 3.11

**実装内容**:
- `app/creator/earnings/page.tsx`
- GET /ledger/entries: 月次収益内訳
- CSV/PDFダウンロードボタン

**コード生成プロンプト**:
```
収益明細ページを実装してください。
- app/creator/earnings/page.tsx
- GET /ledger/entries: {month, entries: LedgerEntry[]}
- Table: 日付、作品、種別、金額
- Button: CSV Download (Client-side生成)
- Button: PDF Download (GET /ledger/pdf/{month})
```

---

## Phase 4: AI Generation Pipeline

### 4.1 TranscribeFunction Lambda

**要件**: REQ-2.2 (音声→テキスト)
**所要時間**: 2時間
**依存関係**: 1.7

**実装内容**:
- Lambda関数: TranscribeAudioHandler
- AWS Transcribe Job起動 (日本語)
- Job完了待機 (ポーリング or EventBridge)
- Transcript取得 → Step Functions Output

**コード生成プロンプト**:
```
TranscribeFunction Lambdaを実装してください。
- Input: {audioS3Url}
- AWS SDK: StartTranscriptionJob (LanguageCode: ja-JP)
- Wait: Job完了までポーリング (5秒間隔、最大5分)
- Output: {transcript: string, confidence: number}
- Error Handling: Retry (maxAttempts: 3)
```

---

### 4.2 BedrockStoryFunction Lambda

**要件**: REQ-2.3 (短編生成)
**所要時間**: 3時間
**依存関係**: 4.1

**実装内容**:
- Lambda関数: GenerateStoryHandler
- Bedrock Claude 3.5 Sonnet呼び出し
- Prompt: "以下の音声テキストから800-1200字の短編小説、タイトル、要約を生成してください"
- JSON出力 {title, body, summary}

**Prompt例**:
```
あなたは短編小説作家です。以下の音声テキストから、800-1200字の短編小説を生成してください。

【音声テキスト】
{transcript}

【要件】
- 800-1200字の短編小説
- 起承転結の構成
- 登場人物は1-2名
- 結末まで明確に

【出力形式】
JSON形式で以下を返却:
{
  "title": "作品タイトル (最大50字)",
  "body": "短編本文 (800-1200字)",
  "summary": "要約 (100字程度)"
}
```

**コード生成プロンプト**:
```
BedrockStoryFunction Lambdaを実装してください。
- Input: {transcript}
- Bedrock API: InvokeModel (modelId: anthropic.claude-3-5-sonnet-20241022-v2:0)
- Prompt: 上記テンプレート
- Output: {title, body, summary}
- Validation: body長さ800-1200字チェック
- Cost Logging: CloudWatch Metrics (InputTokens, OutputTokens)
```

---

### 4.3 ModerationFunction Lambda

**要件**: REQ-2.4 (NG語、個人情報)
**所要時間**: 2時間
**依存関係**: 4.2

**実装内容**:
- Lambda関数: ContentModerationHandler
- NG語辞書 (DynamoDB or S3)
- 個人情報検出 (正規表現: 電話番号、メールアドレス、住所)
- 伏字置換 (●●●)

**コード生成プロンプト**:
```
ModerationFunction Lambdaを実装してください。
- Input: {body}
- NG語辞書: S3 (ng-words.json) or DynamoDB
- 個人情報正規表現: /\d{3}-\d{4}-\d{4}/ (電話), /[\w.-]+@[\w.-]+\.\w+/ (Email)
- 伏字置換: replaceAll(ngWord, '●'.repeat(ngWord.length))
- Output: {moderatedBody, suggestions: string[]}
```

---

### 4.4 PollyFunction Lambda

**要件**: REQ-2.5, REQ-7.6 (TTS生成)
**所要時間**: 2時間
**依存関係**: 4.3

**実装内容**:
- Lambda関数: GenerateTTSHandler
- AWS Polly Neural TTS (Takumi/Kazuha)
- S3保存 (generated-assets)
- プレビュー切り出し (30-45秒)

**コード生成プロンプト**:
```
PollyFunction Lambdaを実装してください。
- Input: {body, voice: 'standard' | 'premium'}
- Polly API: SynthesizeSpeech (VoiceId: Takumi, Engine: neural)
- S3保存: generated-assets/{workSku}/audio.mp3
- ffmpeg: 最初30-45秒切り出し (preview.mp3)
- Output: {audioUrl, previewUrl, duration}
```

---

### 4.5 BedrockImageFunction Lambda

**要件**: REQ-2.6 (挿絵生成)
**所要時間**: 2-3時間
**依存関係**: 4.2

**実装内容**:
- Lambda関数: GenerateIllustrationHandler
- Bedrock Stable Diffusion XL
- Prompt生成: 作品summaryから挿絵プロンプト作成
- S3保存 (512x512, 1024x1024)

**Prompt生成例**:
```typescript
function generateImagePrompt(summary: string, style: string): string {
  const basePrompt = `A ${style} illustration of: ${summary}`;
  const qualityModifiers = "high quality, detailed, professional lighting";
  const negativePrompt = "text, watermark, low quality, blurry";

  return `${basePrompt}, ${qualityModifiers}. Negative prompt: ${negativePrompt}`;
}
```

**コード生成プロンプト**:
```
BedrockImageFunction Lambdaを実装してください。
- Input: {summary, style: 'watercolor' | 'anime' | 'realistic'}
- Prompt生成: generateImagePrompt()
- Bedrock API: InvokeModel (modelId: stability.stable-diffusion-xl-v1)
- Parameters: {width: 1024, height: 1024, cfg_scale: 7, steps: 30}
- S3保存: generated-assets/{workSku}/illustration.png
- Thumbnail生成: 512x512
- Output: {url, thumbUrl, style}
```

---

### 4.6 SaveWorkFunction Lambda

**要件**: REQ-2.8, REQ-3.1 (作品保存、初稿ロック)
**所要時間**: 2時間
**依存関係**: 4.4, 4.5

**実装内容**:
- Lambda関数: SaveWorkHandler
- DynamoDB TransactWriteItems (works, author index)
- lockedAt記録 (初稿保存時刻)

**コード生成プロンプト**:
```
SaveWorkFunction Lambdaを実装してください。
- Input: {workSku, title, body, summary, audioUrl, illustrationUrl?, proof}
- DynamoDB TransactWriteItems:
  1. PutItem: WORK#{workSku} (title, body, lockedAt=now)
  2. PutItem: AUTHOR#{userId} + SK=CREATED#{now} (GSI1)
- Output: {workSku, status: 'saved'}
```

---

### 4.7 NotifyFunction Lambda

**要件**: REQ-2.8 (完了通知)
**所要時間**: 1時間
**依存関係**: 4.6

**実装内容**:
- Lambda関数: NotifyCompletionHandler
- Push通知 (Expo Push Notifications)
- Email通知 (SES)

**コード生成プロンプト**:
```
NotifyFunction Lambdaを実装してください。
- Input: {userId, workSku, title}
- Expo Push Notifications: POST https://exp.host/--/api/v2/push/send
- Message: "作品「{title}」の生成が完了しました"
- Deep Link: yumesyosetu://works/{workSku}
- Output: {notified: true}
```

---

### 4.8 Step Functions統合テスト

**要件**: REQ-2.8 (ワークフロー)
**所要時間**: 2時間
**依存関係**: 4.1〜4.7

**実装内容**:
- E2Eテスト: 音声アップロード → Step Functions起動 → 完了検証
- モック: S3音声ファイル (test-audio.mp3)

**コード生成プロンプト**:
```
Step Functions E2Eテストを実装してください。
- tests/integration/step-functions.test.ts
- Setup: S3にtest-audio.mp3アップロード
- Execute: startExecution(AudioToStoryWorkflow)
- Wait: describeExecution (status='SUCCEEDED')
- Verify: DynamoDB worksテーブルに作品存在確認
- Cleanup: テストデータ削除
```

---

## Phase 5: Payment & Revenue

### 5.1 Stripe Connect Onboarding

**要件**: REQ-6.1, REQ-8.6 (作者送金)
**所要時間**: 3時間
**依存関係**: 2.9

**実装内容**:
- POST /creator/connect/onboard API
- Stripe Connect Account作成
- Onboarding Link生成
- Webhook: account.updated

**コード生成プロンプト**:
```
Stripe Connect Onboardingを実装してください。
- POST /creator/connect/onboard
- Stripe API: accounts.create (type: 'standard')
- AccountLink: accountLinks.create (refresh_url, return_url)
- Webhook: account.updated → stripe_accountsテーブル更新
- Response: {onboardingUrl}
```

---

### 5.2 Stripe Connect Transfer

**要件**: REQ-8.7 (月次送金)
**所要時間**: 2時間
**依存関係**: 5.1, 2.13

**実装内容**:
- MonthlySettlementHandler内で呼び出し
- Stripe Transfers API
- 72h保留期間

**コード生成プロンプト**:
```
Stripe Connect Transfer機能を実装してください。
- Function: createTransfer(userId, amountJPY)
- Stripe API: transfers.create({amount, currency: 'jpy', destination: stripeAccountId})
- Metadata: {userId, month, ledgerEntries}
- Error Handling: 残高不足 → 次月繰越
- Logging: CloudWatch (TransferAmount, Destination)
```

---

### 5.3 広告ネットワーク統合 (Google AdMob)

**要件**: REQ-5.1 (広告視聴)
**所要時間**: 3時間
**依存関係**: 3.10

**実装内容**:
- React Native: AdMob SDK統合
- Rewarded Ad表示
- S2S Postback URL設定 (POST /ad/reward)

**コード生成プロンプト**:
```
Google AdMob統合を実装してください。
- React Native: react-native-google-mobile-ads
- RewardedAd: Interstitial Ad表示
- S2S Callback: AdMob Console → Postback URL設定
- Postback URL: POST /ad/reward?impressionId={IMPRESSION_ID}&revenue={REVENUE}
- HMAC署名検証: verifyAdMobSignature()
```

---

### 5.4 広告収益API統合

**要件**: REQ-8.3 (日次広告収益)
**所要時間**: 2時間
**依存関係**: 5.3

**実装内容**:
- AdMob Reporting API連携
- 日次収益取得 (前日分)
- DailyAdRevenueHandler内で呼び出し

**コード生成プロンプト**:
```
広告収益API統合を実装してください。
- Function: getAdNetworkRevenue(date)
- AdMob API: /reports/generate (metrics: earnings, date range)
- OAuth 2.0認証
- Response: {revenueJPY: number}
- Fallback: モック値 (¥50,000/日)
```

---

### 5.5 PayPayオプション統合 (V1)

**要件**: オープン事項4 (PayPay統合)
**所要時間**: 3時間
**依存関係**: 2.9

**実装内容**:
- PayPay決済SDK統合 (Web, Mobile)
- Webhook処理
- Stripe代替決済手段

**コード生成プロンプト**:
```
PayPay決済統合を実装してください (オプション)。
- POST /payment/paypay/checkout
- PayPay SDK: createPayment({amount, merchantPaymentId})
- Redirect: PayPay Appへ遷移
- Callback: POST /webhooks/paypay → EntitlementService.grant
- Response: {paymentUrl}
```

---

### 5.6 返金処理

**要件**: REQ-6.4 (返金、逆仕訳)
**所要時間**: 2時間
**依存関係**: 2.10

**実装内容**:
- Stripe Webhook: charge.refunded
- 逆仕訳 (ledger_entries)
- Entitlement削除

**コード生成プロンプト**:
```
返金処理を実装してください。
- Webhook: charge.refunded
- ledger_entries: {type: 'refund', amountJPY: -amount}
- DynamoDB DeleteItem: entitlement
- Email通知: 返金完了通知
```

---

### 5.7 A/Bテスト基盤

**要件**: REQ-13.2 (A/Bテスト)
**所要時間**: 2時間
**依存関係**: 2.15

**実装内容**:
- A/Bテスト割り当てロジック (userId % 2)
- バリエーション: CTAボタン順序、プレビュー長
- イベント記録 (experiment.assigned, experiment.converted)

**コード生成プロンプト**:
```
A/Bテスト基盤を実装してください。
- Function: assignExperiment(userId, experimentName): 'control' | 'variant'
- Hash: userId.hashCode() % 2
- DynamoDB: experiment_assignmentsテーブル
- Analytics: experiment.assigned, experiment.converted
- GET /experiments/results: CVR比較
```

---

### 5.8 KPI監視ダッシュボード

**要件**: REQ-13.4 (D1/W1リテンション)
**所要時間**: 2時間
**依存関係**: 2.15

**実装内容**:
- CloudWatch Dashboard
- Metrics: D1Retention, W1Retention, 単話CVR, 広告完了率

**コード生成プロンプト**:
```
KPI監視Dashboardを作成してください。
- CloudWatch Dashboard: yumesyosetu-kpis
- Metrics:
  - D1Retention (Custom Metric from analytics_events)
  - W1Retention
  - PurchaseCVR (purchases / unlocks)
  - AdCompletionRate (ad.viewed / ad.started)
- Alarm: D1 < 45% OR W1 < 25%
```

---

## Phase 6: Testing & Monitoring

### 6.1 Unit Tests: Services

**要件**: REQ-11.1 (監視)
**所要時間**: 3時間
**依存関係**: Phase 2完了

**実装内容**:
- Vitest設定
- CaptureService, WorkService, EntitlementService, AdService, PaymentService, LedgerService
- カバレッジ目標: ≥80%

**コード生成プロンプト**:
```
Vitestでサービスユニットテストを実装してください。
- tests/unit/services/*.test.ts
- CaptureService: WAKE/NIGHT認証ロジック
- WorkService: 編集ロック、プレビュー生成
- EntitlementService: 権限検証
- AdService: UV/RV判定
- Mocks: DynamoDB, Bedrock, Stripe
- Coverage: vitest --coverage (target: 80%)
```

---

### 6.2 Unit Tests: Lambdas

**要件**: REQ-11.1
**所要時間**: 3時間
**依存関係**: Phase 4完了

**実装内容**:
- Step Functions Lambda関数テスト
- TranscribeFunction, BedrockStoryFunction, ModerationFunction

**コード生成プロンプト**:
```
Lambda関数ユニットテストを実装してください。
- tests/unit/lambdas/*.test.ts
- TranscribeFunction: モック音声 → transcript検証
- BedrockStoryFunction: モックtranscript → JSON出力検証
- ModerationFunction: NG語 → 伏字置換検証
- Mocks: AWS SDK (Transcribe, Bedrock, Polly)
```

---

### 6.3 Integration Tests: API

**要件**: REQ-11.1
**所要時間**: 3時間
**依存関係**: Phase 2完了

**実装内容**:
- Supertest or Vitest
- POST /capture/open, GET /works/:workSku, POST /ad/reward, POST /payment/checkout

**コード生成プロンプト**:
```
API統合テストを実装してください。
- tests/integration/api/*.test.ts
- Setup: LocalStack (DynamoDB, S3)
- POST /capture/open: 認証成功/失敗ケース
- GET /works/{workSku}: canReadFull=true/false
- POST /ad/reward: UV/RV判定
- Cleanup: テストデータ削除
```

---

### 6.4 E2E Tests: Playwright (Web)

**要件**: REQ-11.1
**所要時間**: 3時間
**依存関係**: Phase 3完了

**実装内容**:
- Playwright設定
- シナリオ: 作品閲覧 → 広告視聴 → 全文表示
- シナリオ: 単話購入 → Stripe Checkout → 権限付与

**コード生成プロンプト**:
```
Playwright E2Eテストを実装してください。
- tests/e2e/web/*.spec.ts
- Scenario 1: プレビュー → 広告視聴 → 全文表示
- Scenario 2: プレビュー → 単話購入 → Stripe Checkout (test mode)
- Assertions: canReadFull, Entitlement存在確認
- Parallel Execution: 3 workers
```

---

### 6.5 E2E Tests: Detox (Mobile)

**要件**: REQ-11.1
**所要時間**: 3時間
**依存関係**: Phase 3完了

**実装内容**:
- Detox設定 (React Native)
- シナリオ: WAKE認証 → 音声録音 → 作品生成

**コード生成プロンプト**:
```
Detox E2Eテストを実装してください。
- tests/e2e/mobile/*.test.ts
- Setup: Detox + Expo
- Scenario: CaptureScreen → VoiceRecordScreen → GeneratingScreen → WorkDetailScreen
- Mocks: センサーAPI (Battery, Accelerometer)
- Assertions: 作品表示確認
```

---

### 6.6 Load Testing: k6

**要件**: REQ-10.2 (レイテンシ)
**所要時間**: 2時間
**依存関係**: Phase 2完了

**実装内容**:
- k6スクリプト
- シナリオ: GET /works/:workSku (100 VUs, 5min)
- 目標: P95 < 400ms

**コード生成プロンプト**:
```
k6負荷テストを実装してください。
- tests/load/k6-script.js
- Scenario: GET /works/{workSku} (100 VUs, 5min)
- Thresholds: http_req_duration{p(95)}<400ms
- Metrics: RPS, Latency, Error Rate
- Run: k6 run k6-script.js
```

---

### 6.7 CloudWatch Logs統合

**要件**: REQ-11.5 (構造化ログ)
**所要時間**: 2時間
**依存関係**: Phase 2完了

**実装内容**:
- Lambda関数: 構造化ログ (JSON)
- Log Group: /aws/lambda/yumesyosetu-*
- Log Fields: requestId, userId, endpoint, statusCode, latency

**コード生成プロンプト**:
```
構造化ログを実装してください。
- Utility: logger.ts (Winston or Pino)
- Format: JSON {timestamp, level, requestId, userId, message, metadata}
- Lambda Layer: 共通logger
- CloudWatch Insights Query: P95レイテンシ集計
```

---

### 6.8 X-Ray Tracing統合

**要件**: REQ-11.1 (分散トレーシング)
**所要時間**: 1-2時間
**依存関係**: Phase 2完了

**実装内容**:
- Lambda関数: X-Ray SDK統合
- Trace: API Gateway → Lambda → DynamoDB
- Service Map可視化

**コード生成プロンプト**:
```
X-Ray Tracingを統合してください。
- Lambda: Active Tracing有効化
- AWS SDK X-Ray: captureAWS(require('aws-sdk'))
- Segments: captureHTTPsGlobal(require('https'))
- Service Map: API Gateway → Lambda → DynamoDB
- Annotations: userId, workSku
```

---

## まとめ

### タスク統計

- **Phase 1 (Infrastructure)**: 10タスク (14-20時間)
- **Phase 2 (Backend Services)**: 18タスク (38-48時間)
- **Phase 3 (Frontend)**: 12タスク (27-36時間)
- **Phase 4 (AI Pipeline)**: 8タスク (18-24時間)
- **Phase 5 (Payment)**: 8タスク (20-26時間)
- **Phase 6 (Testing)**: 8タスク (22-28時間)

**合計**: 64タスク、推定139-182時間

### クリティカルパス

1. Infrastructure Setup (Phase 1) → 14-20h
2. Core Backend Services (Phase 2) → 38-48h
3. AI Generation Pipeline (Phase 4) → 18-24h
4. Frontend Implementation (Phase 3) → 27-36h
5. Testing & Monitoring (Phase 6) → 22-28h

### 並行実行可能タスク

- Phase 3 (Frontend) ← Phase 2完了後、Phase 4と並行可能
- Phase 5 (Payment) ← Phase 2完了後、Phase 3/4と並行可能
- Phase 6 (Testing) ← Phase 2/3/4完了後、段階的実施

---

**Document Status**: タスク生成完了
**Language**: Japanese
**Version**: 1.0
**Last Updated**: 2025-10-15
