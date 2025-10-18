# Requirements Document

## はじめに

本ドキュメントは、起床直後・夜間初回アンロックの「処理できない時間」を創作機会に変換する短編小説プラットフォーム「Yumesyosetu」の要件を定義します。

### ビジネス価値

- **作者価値**: 起床時・就寝時の創作意欲を即座に作品化し、収益機会を創出
- **読者価値**: 真実性が担保された独特な創作体験と、無料・有料の柔軟な閲覧手段
- **プラットフォーム価値**: 単話販売+広告の二重収益モデルによる持続可能な運用

### 対象ユーザー

- **作者（クリエイター）**: 個人創作者、小説家、ライター
- **読者**: 無料コンテンツを中心に楽しむユーザー、有料課金ユーザー

### 技術スタック

- **Frontend**: Next.js (Web)、React Native/Expo (Mobile)
- **Backend**: AWS Serverless (API Gateway + Lambda + DynamoDB)
- **AI**: AWS Bedrock (テキスト/画像生成)、Transcribe、Polly
- **決済**: Stripe (MVP)、PayPay (V1)

## Requirements

### Requirement 1: WAKE/NIGHT認証システム

**User Story**: 作者として、起床直後や夜間の特定時間に認証された創作機会を得ることで、真実性が担保された作品を投稿したい。

#### Acceptance Criteria

1. **WHEN** ユーザーがアラーム解除後10分以内にアプリを起動 **THEN** システムは **SHALL** WAKE認証を許可し、投稿ウィンドウを開放する
2. **WHEN** ユーザーが夜時間帯(21:00-11:00)に最初のデバイスアンロック/アプリ起動を行う **AND** 直前90分以上の非操作期間が存在する **AND** 環境変化シグナル(充電解除/姿勢変化/光量増加/DND解除/再起動後初回のいずれか)を検出 **THEN** システムは **SHALL** NIGHT認証を許可する
3. **WHEN** 認証ウィンドウが開放される **THEN** システムは **SHALL** 開始時刻から10分間のみ投稿を許可する
4. **IF** 投稿ウィンドウが有効 **THEN** システムは **SHALL** テキストペースト機能を無効化し、外部からのコンテンツ持込を防止する
5. **WHEN** 認証が成立 **THEN** システムは **SHALL** 認証タイプ(WAKE/NIGHT)、スコア(0-100)、根拠シグナルを含むproof objectを生成する
6. **IF** ユーザーが同日に既に認証作品を投稿済み **THEN** システムは **SHALL** 追加の認証投稿を拒否する(回想モードは除外)
7. **WHEN** 認証バッジが表示される **THEN** システムは **SHALL** スコア数値(例: 起床認証 83/100)とツールチップで根拠シグナル詳細を提供する
8. **WHEN** 認証判定を実行 **THEN** システムは **SHALL** POST /capture/open APIで {allowed, proof:{type,score,signals}, windowTtlSec} を返却する

### Requirement 2: 音声入力から短編自動生成

**User Story**: 作者として、30-90秒の音声入力から800-1200字の短編小説を自動生成してもらうことで、素早く作品を完成させたい。

#### Acceptance Criteria

1. **WHEN** ユーザーが音声入力を開始 **THEN** システムは **SHALL** 30秒以上90秒以内の録音を受け付ける
2. **IF** 音声入力が完了 **THEN** システムは **SHALL** AWS Transcribeで音声をテキスト化する
3. **WHEN** テキスト化が完了 **THEN** システムは **SHALL** AWS Bedrockを使用して800-1200字の短編小説、タイトル、要約を生成する
4. **IF** 生成テキストにNG語または個人情報が含まれる **THEN** システムは **SHALL** 該当箇所を伏字(例: ●●●)に置換し、作者に修正提案を表示する
5. **WHEN** 短編生成が完了 **THEN** システムは **SHALL** 標準品質のTTS(AWS Polly)で朗読音声を生成する
6. **IF** 作者がCreator Pro加入者 **AND** 挿絵生成を選択 **THEN** システムは **SHALL** 月間クレジット(例: 30枚)を消費して挿絵をBedrockで生成する
7. **IF** 挿絵クレジットが不足 **THEN** システムは **SHALL** 従量課金での追加購入オプションを提示する
8. **WHEN** 生成処理を実行 **THEN** システムは **SHALL** Step Functionsで非同期ワークフローを管理し、各ステップの状態を追跡する

### Requirement 3: 作品編集とロック機能

**User Story**: 作者として、初稿保存後10分以内に限定的な編集を行えることで、誤字修正をしつつも真実性を維持したい。

#### Acceptance Criteria

1. **WHEN** 作者が初稿を保存 **THEN** システムは **SHALL** 保存時刻をlockedAtフィールドに記録する
2. **IF** 初稿保存から10分経過 **THEN** システムは **SHALL** 本文編集を完全にロックし、誤字修正のみを許可する
3. **WHEN** ロック後に編集が試行される **THEN** システムは **SHALL** 誤字修正以外の変更を拒否し、エラーメッセージを表示する
4. **WHILE** 編集が行われている **THE SYSTEM SHALL** すべての変更を差分ログとして記録し、公開可能な形式で保存する
5. **WHEN** 差分ログが要求される **THEN** システムは **SHALL** タイムスタンプ付きの変更履歴を時系列順に表示する
6. **IF** 作品が公開済み **AND** 編集ウィンドウが終了 **THEN** システムは **SHALL** 本文を不変状態にし、isPublished=trueかつlockedAt>10分を維持する

### Requirement 4: 作品閲覧とプレビュー

**User Story**: 読者として、作品の一部をプレビューして興味を判断し、適切な解錠手段を選択して全文を読みたい。

#### Acceptance Criteria

1. **WHEN** 未解錠ユーザーが作品ページにアクセス **THEN** システムは **SHALL** 本文の15%または600字(長い方)をプレビューとして表示する
2. **IF** 朗読音声が存在 **THEN** システムは **SHALL** 30-45秒のプレビュー音声を提供する
3. **IF** 挿絵が存在 **THEN** システムは **SHALL** 縮小版+透かし入り画像をプレビューで表示する
4. **WHEN** 作者が自分の作品にアクセス **THEN** システムは **SHALL** 常に全文・全コンテンツを表示し、canReadFull=trueを付与する
5. **IF** ユーザーが解錠権限を保持(単話購入/広告視聴/合本購入) **THEN** システムは **SHALL** GET /entitlements/me APIで権限を検証し、全文表示を許可する
6. **WHEN** 解錠手段が選択される **THEN** システムは **SHALL** 単話(¥120-180)、広告視聴(24h解放)、合本(EPUB/PDF)の選択肢を提示する
7. **IF** 作品公開から48時間未満 **THEN** システムは **SHALL** 広告視聴ボタンを非表示にし、latestNoAds=trueフラグを設定する

### Requirement 5: 広告視聴による無制限解錠

**User Story**: 読者として、広告を視聴することで作品を24時間無料で読めることで、気軽にコンテンツにアクセスしたい。

#### Acceptance Criteria

1. **WHEN** ユーザーが広告視聴を選択 **THEN** システムは **SHALL** 広告ネットワークSDKを初期化し、全画面広告を表示する
2. **IF** 広告視聴が完了 **THEN** システムは **SHALL** S2Sポストバックで視聴を検証し、24時間の閲覧権限を付与する
3. **WHEN** 視聴完了が検証される **THEN** システムは **SHALL** entitlementsテーブルに {userId, sku, expiresAt: now+24h} を記録する
4. **IF** 同一ユーザー×同一作品×同一日の初回視聴 **THEN** システムは **SHALL** ad_impressionsにisUV=trueを記録し、ユニーク視聴(UV)として計上する
5. **IF** 同一ユーザー×同一作品×同一日の2回目以降視聴 **THEN** システムは **SHALL** isUV=falseを記録し、リピート視聴(RV)として記録する
6. **WHEN** ユーザーが24時間以内に再度広告視聴 **THEN** システムは **SHALL** 権限期限を再視聴時刻+24時間に延長する
7. **IF** 広告視聴が不正(IVT: Invalid Traffic)と判定 **THEN** システムは **SHALL** 権限付与を拒否し、ad_impressions.status='ivt'を記録する
8. **WHEN** POST /ad/reward APIが呼ばれる **THEN** システムは **SHALL** S2S検証、24h権利付与、台帳計上(UV/RV判定含む)を実行する

### Requirement 6: 単話・合本販売

**User Story**: 読者として、気に入った作品を単話または合本で購入することで、永続的なアクセス権を得たい。

#### Acceptance Criteria

1. **WHEN** ユーザーが単話購入を選択 **THEN** システムは **SHALL** ¥120-¥180の価格で決済フローを開始する
2. **IF** Stripe決済が成功 **THEN** システムは **SHALL** POST /webhooks/* で決済完了を受信し、entitlementsに永続権限(expiresAt=null)を記録する
3. **WHEN** 単話購入が完了 **THEN** システムは **SHALL** ledger_entriesに type='sale_single'、amountJPY、workSku、userIdを記録する
4. **IF** 返金が発生 **THEN** システムは **SHALL** ledger_entriesに逆仕訳(type='refund'、amountJPY負数)を追加し、entitlementsを削除する
5. **WHEN** 合本購入が選択される **THEN** システムは **SHALL** EPUB/PDF形式での複数作品バンドルを提供する
6. **IF** 合本決済が完了 **THEN** システムは **SHALL** 合本に含まれるすべての作品SKUに対してentitlementsを一括付与する
7. **WHEN** 作者レートが適用される **THEN** システムは **SHALL** (売価 - 手数料 - 返金) × 作者レート(例: 85%)を計算し、ledger_entriesに作者取り分を記録する

### Requirement 7: Creator Proサブスクリプション

**User Story**: 作者として、Creator Proに加入することで、挿絵生成クレジット、高品位TTS、分析機能を利用したい。

#### Acceptance Criteria

1. **WHEN** 作者がCreator Pro(例: ¥980/月)に加入 **THEN** システムは **SHALL** subscriptionsテーブルに {userId, planSku:'CREATOR-PRO', status:'active', currentPeriodEnd} を記録する
2. **IF** Creator Pro加入者 **THEN** システムは **SHALL** 月間挿絵クレジット(例: 30枚)をcreator_creditsに付与する
3. **WHEN** 挿絵生成が要求される **THEN** システムは **SHALL** POST /work/illustration APIで残クレジットを確認し、消費可能であれば生成を実行する
4. **IF** 挿絵クレジットが不足 **THEN** システムは **SHALL** 従量課金での追加購入オプションを提示する
5. **WHEN** 挿絵が生成される **THEN** システムは **SHALL** creator_creditsのusedカウントをインクリメントし、illustration:{status:'completed', url, thumbUrl, style}を作品に関連付ける
6. **IF** Creator Pro加入者 **THEN** システムは **SHALL** 標準TTSの代わりに高品位TTS(AWS Pollyの高品質音声)を提供する
7. **WHEN** 月次課金が発生 **THEN** システムは **SHALL** ledger_entriesに type='pro_fee'、amountJPYを記録し、Stripeで自動課金を実行する
8. **IF** Creator Pro解約 **THEN** システムは **SHALL** currentPeriodEnd到達時にstatus='canceled'に更新し、特典アクセスを無効化する

### Requirement 8: 収益台帳と月次精算

**User Story**: 作者として、すべての収益イベントが透明に記録され、月次で自動精算されることで、安心して創作活動に専念したい。

#### Acceptance Criteria

1. **WHEN** 収益イベント(広告視聴/単話購入/サブスク課金/返金/調整)が発生 **THEN** システムは **SHALL** ledger_entriesに不変の仕訳として記録する
2. **IF** 広告視聴が記録される **THEN** システムは **SHALL** type='ad_view_share'、isUV/RVフラグ、revenueJPY(推定)、workSkuを記録する
3. **WHEN** 日次広告収益が確定 **THEN** システムは **SHALL** A_d = R_d / (ΣUV + α×ΣRV) で広告単価を推定する(α=0が既定)
4. **IF** 作品sの日次取り分を計算 **THEN** システムは **SHALL** E_{s,d} = 作者率 × A_d × (UV_s + α×RV_s) を適用し、ledger_entriesに反映する
5. **WHEN** IVTまたは返金が発生 **THEN** システムは **SHALL** 逆仕訳(負数amountJPY)をledger_entriesに追加し、作者取り分を調整する
6. **WHILE** 月次締め処理が実行される(JST基準) **THE SYSTEM SHALL** ユーザーごとにledger_entriesを集計し、支払額を算出する
7. **IF** 月次支払額が最低額(例: ¥1,000)以上 **THEN** システムは **SHALL** 保留期間(例: 72h)後にStripe Connect Transferで送金を実行する
8. **WHEN** 月次精算が完了 **THEN** システムは **SHALL** 明細ダウンロード機能を提供し、CSV/PDF形式で収益内訳を出力可能にする
9. **IF** GET /creator/status APIが呼ばれる **THEN** システムは **SHALL** Creator Pro加入状態、残クレジット、累積収益、次回精算日を返却する

### Requirement 9: 認証・認可とセキュリティ

**User Story**: ユーザーとして、安全にログインし、自分のデータとコンテンツが保護されることで、安心してプラットフォームを利用したい。

#### Acceptance Criteria

1. **WHEN** ユーザーがログインを試行 **THEN** システムは **SHALL** AWS Cognitoで認証を行い、JWT(JSON Web Token)を発行する
2. **IF** APIリクエストが送信される **THEN** システムは **SHALL** Authorization HeaderのJWTを検証し、有効期限とシグネチャを確認する
3. **WHEN** 不正なまたは期限切れのJWTが送信される **THEN** システムは **SHALL** HTTP 401 Unauthorizedを返却する
4. **IF** レート制限を超えるリクエストが発生 **THEN** システムは **SHALL** HTTP 429 Too Many Requestsを返却し、リトライ時間を示すRetry-After Headerを含める
5. **WHEN** 冪等性が必要な操作(決済、広告報酬、作品公開) **THEN** システムは **SHALL** Idempotency-Key Headerを必須とし、重複実行を防止する
6. **WHILE** コンテンツ配信が行われる **THE SYSTEM SHALL** CloudFront署名URLで時限的アクセスを提供し、直接S3アクセスを防止する
7. **IF** ボット/不正トラフィック(IVT)が検出される **THEN** システムは **SHALL** AWS WAFでブロックし、ad_impressions.status='ivt'を記録する
8. **WHEN** 機密データ(API Key、Stripe Secret)が必要 **THEN** システムは **SHALL** AWS Secrets Managerから取得し、環境変数やコードへの直接埋め込みを禁止する
9. **IF** DynamoDBにデータが保存される **THEN** システムは **SHALL** KMS暗号化(Encryption at Rest)を有効化する

### Requirement 10: 非機能要件

**User Story**: ユーザーとして、高速で安定したサービスを利用し、データが安全に管理されることで、快適な体験を得たい。

#### Acceptance Criteria

1. **WHEN** API/コンテンツ配信が稼働中 **THEN** システムは **SHALL** 可用性99.9%を達成する(月間ダウンタイム<43分)
2. **IF** APIレイテンシを測定 **THEN** システムは **SHALL** P95レイテンシ < 400msを維持する(生成処理など非同期処理は除外)
3. **WHEN** トラフィックが急増 **THEN** システムは **SHALL** サーバレスアーキテクチャ(Lambda、DynamoDB)で自動スケールする
4. **IF** 静的コンテンツ(作品本文HTML、画像、音声)が要求される **THEN** システムは **SHALL** CloudFrontでキャッシュし、オリジンへの負荷を最小化する
5. **WHEN** セキュリティ脅威(SQL Injection、XSS、CSRF)が試行される **THEN** システムは **SHALL** AWS WAF、入力検証、エスケープ処理で防御する
6. **IF** 個人情報が取得される **THEN** システムは **SHALL** プライバシーポリシーで利用目的、保管期間、削除権を明示し、同意を取得する
7. **WHEN** ユーザーがデータ削除を要求 **THEN** システムは **SHALL** 30日以内に個人情報を削除し、確認通知を送信する
8. **IF** 睡眠ダッシュボード機能が提供される **THEN** システムは **SHALL** 医療用途ではない旨を明示し、参考情報としての位置付けを示す

### Requirement 11: 監視・運用・バックアップ

**User Story**: 運用チームとして、システムの健全性を監視し、問題を早期検知・対応することで、サービス品質を維持したい。

#### Acceptance Criteria

1. **WHEN** システムが稼働中 **THEN** システムは **SHALL** CloudWatch Metricsで5xx率、レイテンシ、費用、広告ノーフィル率、IVT率、生成失敗率を監視する
2. **IF** 5xx率が1%超過 **OR** P95レイテンシが500ms超過 **THEN** システムは **SHALL** CloudWatch Alarmを発火し、運用チームに通知する
3. **WHEN** 費用がしきい値(例: 月¥100,000)を超過 **THEN** システムは **SHALL** アラートを送信し、予算超過を警告する
4. **IF** 広告IVTスパイク(通常の3倍以上)が発生 **THEN** システムは **SHALL** 自動アラートを発火し、不正調査を促す
5. **WHEN** APIリクエストが処理される **THEN** システムは **SHALL** 構造化ログ(JSON)でリクエストID、ユーザーID、エンドポイント、レスポンス時間、ステータスコードを記録する
6. **IF** 広告S2Sポストバックが受信される **THEN** システムは **SHALL** 監査ログとしてimpressionId、network、adUnitId、revenueJPYを記録する
7. **WHEN** 台帳仕訳が作成される **THEN** システムは **SHALL** 変更不可能なログとして記録し、監査可能な形式で保持する
8. **IF** S3にコンテンツが保存される **THEN** システムは **SHALL** バージョニングを有効化し、誤削除時の復旧を可能にする
9. **WHEN** DynamoDBデータが更新される **THEN** システムは **SHALL** Point-in-Time Recovery(PITR)で過去35日間の任意時点への復元を可能にする
10. **IF** インフラ構成が変更される **THEN** システムは **SHALL** AWS CDKまたはCloudFormationでIaC(Infrastructure as Code)管理し、再現可能性を確保する

### Requirement 12: 対応環境とアクセシビリティ

**User Story**: ユーザーとして、自分が使用するデバイス・ブラウザで問題なくサービスを利用し、アクセシビリティ機能で快適に操作したい。

#### Acceptance Criteria

1. **WHEN** WebアプリがアクセスされるBrowser **THEN** システムは **SHALL** 最新版のChrome、Edge、Safari、Firefoxで正常動作する
2. **IF** モバイルブラウザでアクセス **THEN** システムは **SHALL** iOS SafariおよびAndroid Chromeで最適化されたUIを提供する
3. **WHEN** モバイルアプリがインストールされる **THEN** システムは **SHALL** iOS 16以上およびAndroid 10以上で動作する
4. **IF** Lighthouse a11y監査を実行 **THEN** システムは **SHALL** スコア90以上を達成する
5. **WHEN** キーボードナビゲーションが使用される **THEN** システムは **SHALL** すべてのインタラクティブ要素にフォーカス可視化を提供する
6. **IF** スクリーンリーダーが有効 **THEN** システムは **SHALL** 適切なARIAラベルとセマンティックHTMLで読み上げを支援する
7. **WHEN** カラーコントラストを測定 **THEN** システムは **SHALL** WCAG AA基準(4.5:1以上)を満たす

### Requirement 13: 分析・A/Bテスト

**User Story**: プロダクトチームとして、ユーザー行動を分析し、A/Bテストで改善施策の効果を測定することで、継続的な最適化を実現したい。

#### Acceptance Criteria

1. **WHEN** 重要イベントが発生 **THEN** システムは **SHALL** 以下のイベントを分析基盤に送信する: capture.open, work.publish, read.unlock, read.qualified, ad.viewed{UV/RV}, purchase.completed
2. **IF** A/Bテストが実行される **THEN** システムは **SHALL** CTAボタン順序、プレビュー長、コピー文言、ボタン配置などのバリエーションをランダムに割り当てる
3. **WHEN** A/Bテスト結果を評価 **THEN** システムは **SHALL** コンバージョン率(単話CVR、広告視聴完了率、読了率)を比較し、統計的有意性を判定する
4. **IF** 作者D1/W1リテンション **THEN** システムは **SHALL** 投稿後1日/7日のアクティブ率を計測し、目標(D1≥45%, W1≥25%)との乖離を監視する

### Requirement 14: 法務・ポリシー

**User Story**: ユーザーとして、サービスの利用規約、プライバシー保護、コンテンツガイドラインを明確に理解し、安心して利用したい。

#### Acceptance Criteria

1. **WHEN** ユーザーが初回登録 **THEN** システムは **SHALL** 利用規約への同意を必須とし、著作権(作者帰属)、デジタル返金方針、未成年利用制限、広告表示の明示を含める
2. **IF** プライバシーポリシーが提示される **THEN** システムは **SHALL** 個人情報の利用目的、保管期間、第三者提供なし、削除権の行使方法を明記する
3. **WHEN** コンテンツが投稿される **THEN** システムは **SHALL** コンテンツガイドライン(誹謗中傷・違法コンテンツ・個人特定情報の禁止)を適用し、違反時の削除措置を明示する
4. **IF** 未成年ユーザーが検出される **THEN** システムは **SHALL** 年齢確認を実施し、保護者同意が必要な場合は利用を制限する

## オープン事項

以下の項目は要件定義段階で未確定であり、設計フェーズで決定します:

1. **夜時間帯の既定範囲**: 21:00-11:00の微調整の可否(地域・ユーザー設定で変更可能か)
2. **RV係数α**: 既定0(UV のみ計上)、将来0.25などに変更する場合のビジネス判断基準
3. **挿絵クレジット**: 月間枚数(30枚?)と従量課金価格の決定
4. **PayPay統合方式**: 公式API直接統合 vs PSP(Payment Service Provider)経由のどちらを採用するか

---

**Document Status**: 要件生成完了
**Language**: Japanese
**Last Updated**: 2025-10-15
