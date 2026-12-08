# AWS インフラ構成 v0.3.1

状態：案 / 2026-12-03（v0.3.1：§4.0 リソース一覧を追加、1枚版の構成図を AWS の標準的な描き方・横長に描き直し）

## 0. 前提

### 0.1 ユーザー確定事項（2026-12-03）

| 項目 | 決定 |
|---|---|
| 決済 | **Stripe Connect**（自社ストアで販売し、手数料を差し引いて開発者へ分配） |
| 開発者のストア編集 | **Web の開発者ポータル** |
| CI/CD | **両方**：プラットフォーム自身は CodePipeline でデプロイし、ゲーム開発者は CodePipeline / GitHub Actions など任意の CI からアップロードできる |
| 販売地域 | **日本のみ・円**（ストアは日本語） |
| 価値の核 | AI はプレイヤーPCで動く（API 料金なし）。クラウドは配信・購入・開発者向け機能だけを担う |

### 0.2 v0.2 からの変更

- v0.2 は「無料ゲームのみ・アカウントなし」だった。v0.3 では購入・アカウント・開発者ポータル・審査・SDK ドキュメント・運営 CI/CD を加えた。
- それでも**常時稼働のサーバーは持たない。** API は API Gateway＋Lambda、データは DynamoDB にし、すべてリクエストやイベントがあったときだけ課金される構成にした。
- ウイルス検査は ClamAV の自前運用をやめ、**GuardDuty Malware Protection for S3**（マネージド、1ファイル 100GB まで）にした。そのため、アップロードはチャンク単位をやめて**ファイル単位（`files/{sha256}`）**にした。配信用のチャンク化はサーバー側（Fargate Spot）で行う。

> 金額は概算。東京リージョン、税別。単価の一部は us-east-1 の公開値または記憶ベースであり、確定前に AWS Pricing Calculator で再計算すること。

## 1. 図

| ファイル | 内容 |
|---|---|
| **`aws_single.drawio.png`** | **1枚版（横長）：全アカウント・全フローを1枚に集約。** AWS のリファレンスアーキテクチャ図の描き方に合わせた：線は直角、枠は AWS Cloud → アカウント → リージョン → VPC → サブネットの入れ子（AWS のグループ配色）、アクター（プレイヤー・ゲーム開発者・運営）は左、外部サービスは右、運営 CI/CD 系のアカウントは下段。矢印にはステップ番号のバッジだけを付け、バッジの色で流れを区別（P＝プレイヤー §3.1、D＝開発者・ストアページ §3.2、B＝ビルド §3.3、C＝運営 CI/CD §3.4、灰＝内部連携）。番号の意味は図の下の凡例。**各リソースの用途は §4.0 のリソース一覧**。draw.io で直接編集する（このファイルが正本。生成スクリプトはない） |

図中の番号は §3 の手順表の番号と対応する。

## 2. 要求のカバレッジ

| ご指摘の項目 | 対応する図 | 手順表 | 主な構成要素 |
|---|---|---|---|
| ゲームサイト（ストア）の閲覧 | 00, 01 | 3.1 ① | CloudFront `store.` → S3 `web-store`（静的生成）、検索は静的索引 |
| アカウント作成・ログイン | 01, 02 | 3.1 ②⑨、3.2 ②③ | Cognito（マネージドログイン、メール確認は SES、開発者は MFA 必須） |
| 購入・決済 | 01 | 3.1 ③〜⑦ | API Gateway → Lambda → Stripe Checkout → Webhook → EventBridge → 所有権付与 |
| 返金 | 01 | 3.1 ⑯ | admin / store API → Stripe Refund → Webhook → 所有権取消 |
| インストール | 01 | 3.1 ⑧〜⑫ | `cdn.` から Launcher を配布、署名 Cookie、manifest・チャンク、モデル |
| ゲーム更新（プレイヤー側） | 01, 03 | 3.1 ⑮、3.3 ⑬ | release index（短い TTL）→ 差分チャンク |
| 開発者のゲームアップロード | 03 | 3.3 ①〜③ | ci API（トークン交換・API キー）→ 署名付き PUT → `build-incoming` |
| アップロード時のウイルス検査 | 03, 02 | 3.3 ④⑤、3.2 ⑦ | GuardDuty Malware Protection for S3（ビルドとストア画像の両方） |
| ゲーム更新（開発者側：パッチ配信） | 03 | 3.3 全体 | 新規ファイルだけをアップロード → 新しいビルド → ブランチ切替 |
| SDK ドキュメントの閲覧 | 02, 00 | 3.2 ① | CloudFront `docs.` → S3 `web-docs`（公開）、SDK は `cdn./sdk/` |
| ストアページの公開・修正 | 02 | 3.2 ⑥〜⑬ | partner API → 審査キュー → admin で承認 → ページ生成 Lambda → S3 → 無効化 |
| 開発者の CI/CD からのデプロイ | 03 | 3.3 ①③ | GitHub Actions（OIDC）、開発者自身の CodePipeline＋CodeBuild（API キー） |
| プラットフォーム自身の CI/CD（CodePipeline） | 04, 05 | 3.4 | CodePipeline V2（CDK Pipelines）、CodeBuild、CodeDeploy、アカウント分離 |

## 3. フロー別の手順

### 3.1 プレイヤー

| # | 手順 | 構成要素 | 補足 |
|---|---|---|---|
| ① | ストアを閲覧する（ログイン不要） | CloudFront `store.` → S3 `web-store` | ゲームページは公開・修正時に静的 HTML を生成（SEO と費用のため）。検索は静的な索引 JSON をブラウザ側で検索する（初期のタイトル数を想定） |
| ② | 会員登録・ログインする | Cognito マネージドログイン、SES | メール確認。ソーシャルログインは任意。メール送信は SES（Cognito 標準の送信上限を避けるため） |
| ③ | 購入ボタンを押す | `store./api/checkout` → API Gateway → Lambda | JWT 認可。すでに持っているゲームは拒否 |
| ④ | Checkout セッションを作成する | Lambda → Stripe | `application_fee_amount`＝プラットフォーム手数料、送金先＝開発者の連結アカウント。冪等キー付き |
| ⑤ | 決済する | Stripe の画面 | カード情報は自社に来ない（PCI DSS の範囲を最小化） |
| ⑥ | Webhook を受け取る | Stripe → `/api/webhooks/stripe` → Lambda | 署名を検証。event ID で重複処理を防ぐ |
| ⑦ | 所有権を付与し、購入完了メールを送る | EventBridge `OrderPaid` → Lambda → DynamoDB、SES | 失敗時は DLQ に入れて再処理 |
| ⑧ | Launcher をダウンロードする | `cdn./client/` | Authenticode 署名済みのインストーラー |
| ⑨ | Launcher でログインする | Cognito（PKCE、`http://localhost` コールバック） | リフレッシュトークンは OS の資格情報ストアに保存 |
| ⑩ | ライブラリを取得し、署名 Cookie を受け取る | launcher API → DynamoDB、Secrets Manager（CloudFront 署名鍵） | Cookie の範囲は `/apps/{app_id}/*`、有効期限は短め（例：6時間）。オフライン用の署名付きチケット（例：30日）も発行 |
| ⑪ | インストールする | `cdn./apps/{app}/branches/public.json` → manifest → チャンク | 署名（KMS 鍵）・ハッシュを検証し、原子的に切り替える |
| ⑫ | モデルを取得する | 配布元（Hugging Face 等）または `cdn./models/` | `models.json` に固定した SHA-256 で検証。複数ゲームで共有 |
| ⑬ | ゲームを起動する | Launcher → ゲーム（セッショントークンを環境変数で渡す） | |
| ⑭ | AI を推論する | ゲーム + SDK → 127.0.0.1 → AI Runtime | **クラウド通信なし・API 料金なし** |
| ⑮ | 更新する | branches の JSON（TTL 60秒）を定期的に確認 → 差分チャンク | 無効化は不要 |
| ⑯ | 返金する | store / admin API → Stripe Refund → Webhook `charge.refunded` → 所有権を取消 | 返金の条件は §8 の未決事項 |

無料ゲームは、③〜⑥の代わりに「入手」API で所有権を付与する（Stripe を通らない）。

### 3.2 開発者：登録・ストアページ

| # | 手順 | 構成要素 | 補足 |
|---|---|---|---|
| ① | SDK ドキュメントを閲覧する（ログイン不要） | CloudFront `docs.` → S3 `web-docs` | 静的サイト（全文検索は静的索引）。SDK・CLI・サンプルは `cdn./sdk/` と GitHub Releases |
| ② | 開発者ポータルに登録する | CloudFront `partner.` → S3 `web-partner`（SPA） | 配信契約・規約に同意する |
| ③ | ログインする（MFA 必須） | Cognito（同じユーザープールの `developer` グループ） | 組織・メンバー・ロールは DynamoDB で管理 |
| ④ | 本人確認・振込口座の登録へ進む | partner API → Stripe Connect（Express アカウントのオンボーディング URL） | **本人確認（KYC）を Stripe に任せる。** これが「信頼できる開発者」の確認を兼ねる |
| ⑤ | KYC を入力する | Stripe の画面 | 売上・振込は Stripe Express ダッシュボードで確認できる（自前の画面は不要） |
| ⑥ | ストア画像をアップロードする | 署名付き PUT → S3 `media-incoming` | |
| ⑦ | 画像を検査・変換する | GuardDuty → EventBridge → 画像変換 Lambda → `media-published` | 感染・不正な形式は拒否。WebP に変換し、複数サイズを作る |
| ⑧ | 下書きを保存し、価格を設定し、審査を申請する | partner API → DynamoDB | 価格は Stripe の Product / Price として作成。下書きと公開版を別々に保存 |
| ⑨ | 運営が審査する | CloudFront `admin.`（WAF の IP 制限）→ スタッフ用プール（MFA） | 差分を表示し、承認または差し戻し |
| ⑩ | 承認する | admin API → EventBridge `PageApproved` | 監査ログを残す |
| ⑪ | HTML・索引を書き出す | ページ生成 Lambda → S3 `web-store` | ゲームページ、一覧、検索索引、sitemap、OGP |
| ⑫ | キャッシュを無効化する | CloudFront `store.` | 変更したパスだけ（月1,000パスまで無料） |
| ⑬ | 公開後に修正する | ⑧〜⑫を再実行 | 審査は差分だけ。価格変更・セールも同じ流れ |

### 3.3 ビルド：アップロード・検査・公開・更新

| # | 手順 | 構成要素 | 補足 |
|---|---|---|---|
| ① | 認証する | GitHub Actions：OIDC トークン → `/api/ci/token`（短命トークンに交換）。開発者の CodePipeline / CodeBuild・手元 PC：ポータルで発行した API キー | API キーはアプリ・権限・期限でスコープを絞る。開発者は自分の Secrets Manager に保管する |
| ② | 新規ファイルを照会する | ci API → DynamoDB | ファイル一覧（パス・サイズ・SHA-256）を送ると、未保有のファイルだけに署名付き URL（大きいファイルはマルチパート）が返る |
| ③ | 新規ファイルだけを PUT する | S3 `build-incoming/{app}/files/{sha256}` | 再開できる。前回と同じファイルは送らない（パッチのアップロードは差分だけ） |
| ④ | アップロード時に自動で検査する | GuardDuty Malware Protection for S3 | 結果は S3 オブジェクトのタグに付く。**バケットポリシーで、検査済みタグの無いオブジェクトの読み取りを拒否する** |
| ⑤ | 検査結果を受け取る | EventBridge → ci Lambda → DynamoDB | 感染していればビルドを却下し、開発者と運営に通知する |
| ⑥ | 構造・Runtime 互換・AI Pack を検査する | Step Functions → Lambda | commit を受けた後、全ファイルの検査が終わるまで待つ |
| ⑦ | パッケージ化する | Fargate Spot（public subnet、受信なし、実行中だけ課金） | SHA-256 を再計算し、チャンク化（FastCDC）・zstd 圧縮・manifest を生成。中断されたら Step Functions が再試行する |
| ⑧ | チャンクを書き込む | S3 `dist/apps/{app}/chunks/` | 未保有のチャンクだけ。アプリごとの名前空間にして、署名 Cookie の範囲と一致させる |
| ⑨ | manifest に署名する | KMS | |
| ⑩ | ビルドを ready にする | DynamoDB | |
| ⑪ | 結果を通知する | SES（必要なら開発者の Webhook にも） | CLI は `--wait` で状態を確認する |
| ⑫ | ブランチを切り替える | internal / beta：CI から可。public：ポータル＋MFA（初回公開は運営の審査あり） | 署名済みの `branches/{branch}.json` を書く。ロールバックは1つ前を指し直すだけ |
| ⑬ | プレイヤー側を更新する | Launcher が次の確認時に差分を取得 | |

開発者の CodePipeline の例：Source（開発者のリポジトリ）→ CodeBuild（Godot で Windows 向けに書き出し、`agp build upload`。API キーは Secrets Manager から環境変数へ）→ 手動承認（任意）→ CodeBuild（`agp release set --branch beta`）。テンプレートを SDK ドキュメントで提供する。

### 3.4 プラットフォーム自身の CI/CD

| # | 手順 | 構成要素 | 補足 |
|---|---|---|---|
| ① | push / タグ付けする | GitHub → CodeConnections → CodePipeline V2 | モノレポ。パスでフィルタし、変更のあった部分だけを実行する |
| ② | ビルド・テストする | CodeBuild（Linux arm：lint・unit・`cdk synth`・依存監査）、CodeBuild Windows（Launcher・Runtime） | Windows イメージを東京で使えるかは要確認。使えない場合は GitHub Actions の Windows ランナーでビルドし、成果物を S3 経由で渡す |
| ③ | コード署名する | クラウド HSM 型のコード署名サービス（AWS 外） | 鍵を CI に置かない。サービスは §8 で選定 |
| ④ | staging にデプロイする | CDK → CloudFormation（staging アカウント） | 本番と同じ構成。Stripe はテストモード |
| ⑤ | E2E テストを行う | CodeBuild | 会員登録 → テスト購入 → アップロード（EICAR で検査を確認）→ インストール → 返金 |
| ⑥ | 手動で承認する | CodePipeline の承認アクション（課金なし） | |
| ⑦ | 本番にデプロイする | CDK → CloudFormation（production アカウント） | Lambda は CodeDeploy でカナリア（10% → 100%）、アラームが出たら自動で戻す |
| ⑧ | サイト・ドキュメントを反映する | S3 同期 → CloudFront 無効化 | store / partner / admin / docs |
| ⑨ | Launcher・Runtime を配布する | `dist/client/beta.json` → `stable.json`（rollout %） | クラッシュ率で配布を止める |

## 4. 構成要素の一覧

### 4.0 リソース一覧と用途（構成図 `aws_single.drawio.png` の全リソース）

構成図に描いた全リソースについて、**何のために置いているか**をまとめる。「フロー」列の記号は図の矢印と同じ（P＝プレイヤー §3.1、D＝開発者・ストアページ §3.2、B＝ビルド §3.3、C＝運営 CI/CD §3.4）。「課金」列の「従量」は、使われたときだけ課金され、待機中はほぼ$0 という意味。詳細な設定は §4.1〜4.5、費用は §6。

#### (1) 利用者・外部（AWS の外）

| # | 図のラベル | 種類 | 用途（何のためか） | フロー | 費用 |
|---|---|---|---|---|---|
| R01 | プレイヤー：ブラウザ | 利用者 | ストアの閲覧、会員登録、購入、返金申請、Launcher のダウンロード | P①〜⑧⑯ | — |
| R02 | Launcher | 自社クライアント（Rust） | ログイン、ライブラリ表示、ゲーム・モデルのインストールと更新、署名・ハッシュの検証、ゲームの起動 | P⑨〜⑮ | — |
| R03 | ゲーム + SDK | 開発者のゲーム | SDK を通じてローカルの AI Runtime を呼ぶ。クラウドとは通信しない | P⑬⑭ | — |
| R04 | AI Runtime (llama.cpp) | 自社クライアント（Rust） | **価値の中心。** プレイヤーPC上で LLM を動かし、NPC 会話・判断・Cardinal を処理する。API 料金なし | P⑭ | $0（プレイヤーPCの計算資源） |
| R05 | 開発者：ブラウザ | 利用者 | SDK ドキュメント閲覧、ポータル登録、KYC、ストアページ編集、審査申請、public 公開 | D①〜⑬ | — |
| R06 | GitHub Actions (OIDC) | 開発者の CI | ゲームを書き出し、`agp` CLI でアップロードする。OIDC トークンを短命トークンに交換するので、長期のキーを持たない | B①〜③⑫ | 開発者負担 |
| R07 | 開発者自身の AWS：CodePipeline | 開発者の CI/CD | 開発者のリポジトリの変更を起点に、書き出し → アップロード → ブランチ切替を自動で流す | B①〜③⑫ | 開発者負担 |
| R08 | 開発者自身の AWS：CodeBuild | 開発者の CI/CD | Godot でのビルド書き出しと `agp build upload` / `agp release set` の実行 | B①〜③ | 開発者負担 |
| R09 | 開発者自身の AWS：Secrets Manager | 開発者の CI/CD | ポータルで発行した API キーを保管し、CodeBuild に環境変数で渡す | B① | 開発者負担 |
| R10 | 運営スタッフ | 利用者 | admin コンソールでストアページの審査・承認、撤回、返金、利用者対応 | D⑨⑩、P⑯ | — |
| R11 | GitHub（プラットフォームのモノレポ） | ソース管理 | プラットフォーム自身のコード（Web・API・Lambda・CDK・Launcher・Runtime・SDK）。push で運営 CI/CD が動く | C① | GitHub 料金 |
| R12 | Stripe Checkout・Connect | 外部 SaaS | 決済画面（カード情報を自社で扱わない）、開発者の KYC・振込口座、売上の分配と振込、返金。結果は Webhook で受け取る | P④⑤⑥⑯、D④⑤ | 決済手数料（売上に比例） |
| R13 | モデル配布元（Hugging Face 等） | 外部配布元 | GGUF モデルの取得元。SHA-256 を固定して検証する。再配布可能なモデルは `cdn./models/` からも配る | P⑫ | $0 |
| R14 | コード署名サービス（AWS 外） | 外部 SaaS | Launcher・Runtime の Authenticode 署名。署名鍵を CI に置かないためクラウド HSM 型を使う（§8 D4 で選定） | C③ | 月$10前後の想定 |

#### (2) AWS Organizations・運営 CI/CD・staging

| # | 図のラベル | AWS サービス | アカウント | 用途（何のためか） | フロー | 課金 |
|---|---|---|---|---|---|---|
| R15 | management / log-archive / security | Organizations（＋CloudTrail 組織証跡、GuardDuty 委任管理） | management ほか | 請求の一元化、アカウントの作成と SCP によるガードレール、全アカウントの操作ログの集約（log-archive）、セキュリティサービスの集中管理（security） | 全体 | 無料（証跡の保存は S3 料金） |
| R16 | CodeConnections | AWS CodeConnections | tooling | GitHub のモノレポと CodePipeline をつなぐ（push・タグを検知する） | C① | 無料 |
| R17 | CodePipeline V2 (CDK Pipelines) | AWS CodePipeline | tooling | 運営のデプロイの流れを制御する：ビルド → staging → E2E → 手動承認 → production。アカウントをまたいでデプロイする | C①〜⑨ | 実行時間の従量（月100分無料） |
| R18 | CodeBuild（テスト・cdk synth・Windows ビルド） | AWS CodeBuild | tooling | lint・ユニットテスト・`cdk synth`・依存監査、Windows 向けの Launcher / Runtime ビルド、E2E テスト | C②③⑤ | ビルド時間の従量 |
| R19 | ECR | Amazon ECR | tooling | チャンク化用コンテナ（Fargate のタスク）のイメージを置く。production から読み取る | C②、B⑦ | 保存量の従量（小） |
| R20 | staging アカウント | CloudFormation（CDK でデプロイ） | staging | 本番と同じ構成の検証環境。Stripe はテストモード。E2E（会員登録 → テスト購入 → アップロードと EICAR 検査 → インストール → 返金）をここで行う | C④⑤ | 本番の縮小版（約$5〜10） |

#### (3) production アカウント：エッジ

| # | 図のラベル | AWS サービス | 用途（何のためか） | フロー | 課金 |
|---|---|---|---|---|---|
| R21 | Route 53 + ACM | Route 53、Certificate Manager | 独自ドメイン（store / partner / admin / docs / cdn / auth）の DNS と、HTTPS 証明書（CloudFront 用は us-east-1） | 全体 | ホストゾーン月$0.5＋クエリ。証明書は無料 |
| R22 | WAF store/partner/admin | AWS WAF | 公開 API と画面を守る：マネージドルール、レート制限（購入・ログインの総当たり対策）、admin は IP 許可リスト。HTTP API に直接付けられないため CloudFront に付ける | P、D | Web ACL＋ルールの月額（約$8） |
| R23 | CloudFront `store.` | CloudFront | ストアの入口。静的ページ（`web-store`）、ストア画像（`/media`）、API（`/api` → API Gateway）を1つのドメインで配る | P①③⑩⑯ | 従量（1TB/月まで無料枠） |
| R24 | CloudFront `docs.` | CloudFront | SDK ドキュメントサイトを公開で配る（ログイン不要） | D① | 同上 |
| R25 | CloudFront `partner.` | CloudFront | 開発者ポータル（SPA）と partner / ci API の入口。CI からのアップロード要求もここを通る | D②〜⑬、B①② | 同上 |
| R26 | CloudFront `admin.` | CloudFront | 運営コンソール（SPA）と admin API の入口。WAF で IP を制限する | D⑨⑩ | 同上 |
| R27 | CloudFront `cdn.` | CloudFront | 配信物の入口：ゲームのチャンク・manifest・ブランチ（`/apps/*` は署名 Cookie 必須）、Launcher インストーラー（`/client/`）、モデル（`/models/`）、SDK（`/sdk/`） | P⑧⑪⑫⑮ | 同上（量に比例する費用の大半） |

#### (4) production アカウント：静的コンテンツ（S3）

| # | 図のラベル | AWS サービス | 用途（何のためか） | フロー | 課金 |
|---|---|---|---|---|---|
| R28 | web-store / docs / partner / admin | S3（4バケット） | 4つのサイトの静的ファイル。store はページ生成 Lambda が書き、ほかは運営 CI/CD が同期する。CloudFront からだけ読める（OAC） | P①、D①②⑪、C⑧ | 保存量・リクエストの従量 |
| R29 | media-published | S3 | 検査・変換済みのストア画像（WebP・複数サイズ） | D⑦ | 同上 |
| R30 | dist | S3 | 配信物の正本：`apps/{app}/chunks`・`manifests`・`branches`、`client/`（Launcher）、`models/`、`sdk/`、`revocations.json` | B⑧⑫、C⑨、P⑪⑮ | 同上（容量の大半） |

#### (5) production アカウント：認証

| # | 図のラベル | AWS サービス | 用途（何のためか） | フロー | 課金 |
|---|---|---|---|---|---|
| R31 | Cognito（利用者プール＋スタッフ用プール） | Amazon Cognito | 会員登録・ログイン（マネージドログイン）と JWT の発行。開発者は `developer` グループで MFA 必須。Launcher は PKCE でログイン。運営は別プール（MFA）で利用者と分離する | P②⑨、D③⑨ | 1万 MAU まで無料 |
| R32 | SES | Amazon SES | 会員登録の確認メール、購入完了・返金・ビルド結果・審査結果の通知 | P②⑦、D、B⑪ | 送信数の従量（小） |

#### (6) production アカウント：API（リクエスト時だけ動く）

| # | 図のラベル | AWS サービス | 用途（何のためか） | フロー | 課金 |
|---|---|---|---|---|---|
| R33 | API Gateway HTTP API | API Gateway | すべての API の受け口。JWT（Cognito）と Lambda オーソライザー（CI トークン / API キー）で認可し、モジュールごとの Lambda に振り分ける | P、D、B | リクエスト数の従量 |
| R34 | Lambda store・checkout・library・launcher | Lambda | プレイヤー向け API：動的な価格情報、無料入手、Stripe Checkout セッションの作成、ライブラリ、署名 Cookie とオフラインチケットの発行、返金申請 | P③④⑩⑯ | 実行時間の従量 |
| R35 | Lambda partner・admin | Lambda | 開発者向け（組織・アプリ・ストアページ・価格・画像の署名付き URL・API キー・Stripe オンボーディング・public 公開）と運営向け（審査・撤回・返金）の API | D②〜⑬、P⑯ | 同上 |
| R36 | Lambda ci | Lambda | CI 向け API：OIDC トークンの交換、ビルドの作成、未保有ファイルの照会と署名付き URL、commit、状態確認、ブランチの切替（署名済み `branches/*.json` の書き込み） | B①②⑤⑫ | 同上 |
| R37 | Lambda Stripe Webhook | Lambda | Stripe からの通知（支払い完了・返金・Connect アカウント更新）を受け、署名検証と重複排除をしてから EventBridge に流す。**所有権はここを起点にだけ付与する** | P⑥⑦⑯、D⑤ | 同上 |
| R38 | DynamoDB | DynamoDB（オンデマンド、PITR） | 業務データの正本：ユーザー、組織、アプリ、ストアページ、価格、注文、所有権、ビルド、ファイルの検査結果、ブランチ、CI 資格情報、監査ログ、Webhook の処理済み記録（§4.3） | P、D、B | 読み書きの従量（約$2） |
| R39 | Secrets Manager（Stripe キー・CloudFront 署名鍵） | Secrets Manager | Stripe のシークレットキーと Webhook 署名シークレット、署名 Cookie 用の CloudFront 秘密鍵を保管し、Lambda だけが読む | P④⑥⑩ | 1シークレット月$0.4 |

#### (7) production アカウント：イベント処理（イベント時だけ動く）

| # | 図のラベル | AWS サービス | 用途（何のためか） | フロー | 課金 |
|---|---|---|---|---|---|
| R40 | EventBridge | EventBridge（カスタムバス） | 処理をつなぐハブ。`OrderPaid`・`OrderRefunded`・`PageApproved`・`ScanResult`・`BuildCommitted` などを受け、担当の Lambda / Step Functions に配る（§4.5） | P⑦、D⑦⑩⑪、B⑤⑥ | イベント数の従量 |
| R41 | Lambda 所有権の付与・取消 | Lambda | 支払い完了で所有権を付与し、返金で取り消す。購入完了メールの送信も起動する | P⑦⑯ | 実行時間の従量 |
| R42 | Lambda ページ生成 (SSG) | Lambda | 承認されたストアページから HTML・一覧・検索索引・sitemap・OGP を生成して `web-store` に書き、CloudFront の該当パスを無効化する | D⑪⑫⑬ | 同上 |
| R43 | Lambda 画像変換 | Lambda | 検査済みのストア画像を WebP・複数サイズに変換して `media-published` に置く | D⑦ | 同上 |
| R44 | Step Functions ビルド処理 | Step Functions | ビルドの一連の処理を順に実行し、失敗・中断時に再試行する：検査待ち → 構造検査 → チャンク化 → 署名 → ready → 通知 | B⑥〜⑪ | 状態遷移の従量 |
| R45 | Lambda 構造・互換・AI Pack 検査 | Lambda | ビルドの構造、対応する Runtime のバージョン、AI Pack（プロンプト・スキーマ・モデル指定）の妥当性を検査する | B⑥ | 実行時間の従量 |
| R46 | Fargate Spot チャンク化 | ECS on Fargate Spot | Lambda の上限（15分・容量）を超える重い処理：SHA-256 の再計算、FastCDC でのチャンク化、zstd 圧縮、manifest の生成、`dist` への書き込み。実行中だけ課金 | B⑦⑧ | 実行時間の従量（Spot で約7割引き） |
| R47 | KMS manifest 署名 | KMS | manifest と `branches/*.json` に署名する（鍵は KMS の外に出ない）。Launcher は公開鍵で改ざんを検出する | B⑨⑫ | 鍵1つ月$1＋署名回数 |

#### (8) production アカウント：アップロード・ウイルス検査

| # | 図のラベル | AWS サービス | 用途（何のためか） | フロー | 課金 |
|---|---|---|---|---|---|
| R48 | build-incoming / media-incoming | S3（2バケット） | 開発者からのアップロードを検査前に一時的に受け入れる場所。ビルドは `files/{sha256}` 単位、画像はページ単位。**検査済みタグの無いオブジェクトはバケットポリシーで読み取り拒否**。期限で自動削除 | B③、D⑥ | 保存量・リクエストの従量 |
| R49 | GuardDuty Malware Protection for S3 | GuardDuty | アップロードされたファイルを自動でウイルス検査し、結果をタグと EventBridge に出す。定義ファイルの更新や検査サーバーの運用が不要 | B④⑤、D⑦ | 検査量（GB）＋オブジェクト数の従量 |

#### (9) production アカウント：運用

| # | 図のラベル | AWS サービス | 用途（何のためか） | フロー | 課金 |
|---|---|---|---|---|---|
| R50 | CloudWatch アラーム | CloudWatch | Lambda のエラー、DLQ の滞留、Step Functions の失敗、5xx、カナリアの異常を検知して通知する。ログの保存先も兼ねる | 全体、C⑦ | アラーム数・ログ量の従量（約$3） |
| R51 | CloudTrail | CloudTrail（組織証跡） | 全アカウントの API 操作を記録し、log-archive に集める（不正操作の調査・監査用） | 全体 | 管理イベント1証跡は無料 |
| R52 | Budgets | AWS Budgets | 月額予算の超過・急増を通知する（費用を抑える方針の歯止め） | 全体 | 2予算まで無料 |
| R53 | CodeDeploy Lambda カナリア | CodeDeploy | 本番の Lambda を 10% → 100% で段階的に切り替え、アラームが出たら自動で元に戻す | C⑦ | Lambda 向けは無料 |

#### (10) 図には描いていない付随リソース

図を読みやすくするため省略しているが、構成に含まれるもの。

| # | リソース | AWS サービス | 置き場所 | 用途（何のためか） | 課金 |
|---|---|---|---|---|---|
| R54 | VPC・public subnet・セキュリティグループ | VPC | production | Fargate のタスクを動かすためだけのネットワーク。受信ルールなし、NAT なし（S3 へは Gateway エンドポイント） | 無料（NAT を置かないため） |
| R55 | ECS クラスター・タスク定義 | ECS | production | Fargate Spot のチャンク化タスクの定義（CPU・メモリ・イメージ・IAM ロール） | 無料 |
| R56 | SQS DLQ | SQS | production | EventBridge・Lambda で失敗したイベントを捨てずに保持し、再処理できるようにする | ほぼ$0 |
| R57 | SNS トピック | SNS | production ほか | CloudWatch アラーム・Budgets の通知をメールや Slack に届ける | ほぼ$0 |
| R58 | CloudWatch Logs | CloudWatch | 各アカウント | Lambda・Step Functions・Fargate・API Gateway のログ。保存期間を設定して費用を抑える | 取り込み・保存量の従量 |
| R59 | `logs` バケット | S3 | log-archive | CloudFront・S3 アクセスログと CloudTrail の保存先。ライフサイクルで古いものを削除 | 保存量の従量 |
| R60 | Cost Anomaly Detection | Cost Explorer | management | 費用の異常な増加を自動で検知する | 無料 |
| R61 | IAM Identity Center | IAM Identity Center | management | 運営メンバーが各アカウントに入るための SSO。長期のアクセスキーを作らない | 無料 |
| R62 | IAM ロール・SCP | IAM、Organizations | 全アカウント | Lambda・Fargate・CodeBuild ごとの最小権限、クロスアカウントデプロイ用ロール、GitHub OIDC の信頼設定、全体の禁止事項（SCP） | 無料 |
| R63 | CloudFormation スタック | CloudFormation（CDK） | staging・production | 全リソースをコードで作成・更新する単位。手作業の変更をしない | 無料 |
| R64 | Cognito マネージドログインのドメイン（`auth.`） | Cognito、ACM | production | ログイン画面のドメイン。ストア・ポータル・Launcher で共通 | 無料 |
| R65 | GuardDuty（アカウントの脅威検出） | GuardDuty | 全アカウント（security で委任管理） | 認証情報の悪用や不審な API 操作の検出。Malware Protection for S3 とは別の機能 | イベント量の従量（小） |
| R66 | Pipeline のアーティファクト用バケット | S3 | tooling | CodePipeline のステージ間で成果物を受け渡す | 保存量の従量（小） |

### 4.1 ドメインと CloudFront（ディストリビューションは5つ、Web ACL は1つを共有）

| ドメイン（仮） | オリジン | 公開範囲 | WAF |
|---|---|---|---|
| `store.example.jp` | S3 `web-store`、`/media/*` は S3 `media-published`、`/api/*` は API Gateway | 公開 | あり（マネージドルール＋レート制限） |
| `partner.example.jp` | S3 `web-partner`、`/api/*` は API Gateway | ログイン必須（SPA） | あり |
| `admin.example.jp` | S3 `web-admin`、`/api/*` は API Gateway | スタッフのみ | あり（IP 許可リスト） |
| `docs.example.jp` | S3 `web-docs` | 公開 | なし（静的・低リスク） |
| `cdn.example.jp` | S3 `dist` | `/apps/*` は署名 Cookie が必須、`/client/` `/models/` `/sdk/` は公開 | なし（費用。悪用が見えたら追加） |
| `auth.example.jp` | Cognito マネージドログイン | 公開 | Cognito 側の保護 |

ACM 証明書と CloudFront 用の WAF は us-east-1 に置く。API Gateway の HTTP API は WAF を直接付けられないため、CloudFront を前段に置いて WAF をかける。

### 4.2 S3 バケット

| バケット | 用途 | 設定 |
|---|---|---|
| `web-store` / `web-partner` / `web-admin` / `web-docs` | 静的サイト | OAC、バージョニング |
| `media-incoming` → `media-published` | ストア画像（検査前 → 公開） | incoming は1日で削除 |
| `build-incoming` | ビルドのファイル（検査前） | 検査済みタグの無いものは読み取り拒否。30日で削除 |
| `dist` | チャンク、manifest、branches、client、models、sdk、catalog | OAC。古いビルドのチャンクは参照数を見て GC |
| `logs`（log-archive アカウント） | CloudFront・S3 アクセスログ、CloudTrail | 保存期間を設定 |

### 4.3 DynamoDB（オンデマンド、PITR 有効）

`users`（プロフィール）、`orgs`（開発者組織・メンバー・Stripe 連結アカウント ID）、`apps`、`store_pages`（下書き / 公開版 / 審査状態）、`prices`、`orders`（Stripe の Checkout / PaymentIntent ID）、`entitlements`（ユーザー × アプリ）、`builds`、`files`（sha256 → 検査結果）、`branches`、`ci_credentials`（ハッシュ化した API キー・OIDC の信頼設定）、`audit_log`、`webhook_events`（冪等性の管理）。

### 4.4 API（API Gateway HTTP API ＋ Lambda。モジュールごとに関数を分ける）

| モジュール | 主な機能 | 認可 |
|---|---|---|
| store | 価格・在庫の動的情報、無料入手、返金申請 | 一部公開 / JWT |
| checkout | Checkout セッションの作成 | JWT |
| library / launcher | ライブラリ、署名 Cookie、オフラインチケット | JWT |
| partner | 組織、アプリ、ページ、価格、画像の署名付き URL、ブランチ、API キー、Stripe オンボーディング | JWT＋developer グループ＋MFA |
| ci | トークン交換、ビルド作成、未保有ファイル照会、commit、状態確認、ブランチ切替 | Lambda オーソライザー（CI トークン / API キー） |
| admin | 審査、撤回、返金、利用者対応 | スタッフ用プールの JWT＋WAF の IP 制限 |
| webhooks | Stripe（Checkout、返金、Connect アカウントの更新） | Stripe 署名 |

### 4.5 イベント（EventBridge のカスタムバス）

`OrderPaid`、`OrderRefunded`、`PageApproved`、`ScanResult`（GuardDuty からのデフォルトバス経由）、`BuildCommitted`、`BuildReady`、`BuildRejected`、`ConnectAccountUpdated`。失敗したら SQS の DLQ に入れ、CloudWatch でアラームを出す。

## 5. セキュリティ・運用

- **アカウント分離**：management / log-archive / security / tooling / staging / production。人のアクセスは IAM Identity Center（無料）経由に限る。
- **ネットワーク**：VPC を必要とするのは Fargate だけ（public subnet、受信ルールなし、NAT なし）。Lambda は VPC の外に置く。
- **シークレット**：Stripe のシークレットキー、Webhook の署名シークレット、CloudFront の署名鍵は Secrets Manager に置き、ローテーション手順を用意する。manifest の署名は KMS（鍵を取り出せない）。
- **決済**：カード情報は扱わない（Stripe Checkout）。Webhook は署名検証＋冪等。所有権は Webhook でだけ付与する（ブラウザ側の戻り URL は信用しない）。
- **ウイルス検査**：ビルドとストア画像は全ファイルを GuardDuty で検査する。同じ SHA-256 のファイルは1回だけ検査する。100GB を超えるファイルは受け付けない（制限として文書化）。
- **撤回**：admin から `revocations.json` を更新すると、Launcher は起動前に確認する。
- **監視**：CloudWatch アラーム（Lambda のエラー、DLQ、Step Functions の失敗、5xx）を SNS 経由でメールや Slack に送る。CloudTrail の組織証跡、Budgets、Cost Anomaly Detection。
- **バックアップ**：DynamoDB の PITR、S3 のバージョニング（web、dist の metadata）。復元手順を四半期ごとに試す。
- **個人情報**：退会したら Cognito とプロフィールを削除する。注文記録は帳簿保存義務に従って保持する（期間は §8 で確認）。会話データはプレイヤーPCから出ない。

## 6. 費用（月額概算、低トラフィック時）

想定：会員1,000人、月20ビルド、新規に検査するファイル 100GB、配信 1TB 以内。

| 区分 | 主な内訳 | 月額概算 |
|---|---|---|
| production | WAF（Web ACL＋ルール）約$8、S3 約$8、GuardDuty 検査（us-east-1 の公開値 $0.09/GB の場合、100GB で約$9＋オブジェクト課金）、DynamoDB 約$2、KMS・Secrets Manager 約$2、CloudWatch 約$3、Route 53 約$1、API Gateway・Lambda・Step Functions・EventBridge・SES・Fargate Spot 合計約$2、Cognito $0（1万 MAU まで）、CloudFront $0（1TB まで） | **約$35〜40** |
| staging | 同じ構成（WAF なし・データ量が少ない） | 約$5〜10 |
| tooling | CodePipeline V2（月100分は無料、超過分は $0.002/分）、CodeBuild（Linux と Windows）、ECR | 約$5〜15 |
| **AWS 合計** | | **約$45〜65** |
| 量に比例する費用 | 配信 egress（1TB 超過分、日本向け 約$0.114/GB と認識）、GuardDuty の検査量、Cognito の1万 MAU 超過分 | 利用量次第 |
| AWS 外 | Stripe 決済手数料（売上に比例。Connect の料金体系は日本の料金ページで要確認）、コード署名サービス（月$10前後の想定）、ドメイン | |

v0.2 の $5 から増えた主な理由は、購入とアカウントを扱うために必要になった WAF、ウイルス検査、staging 環境、CI/CD。いずれも、停止中は時間課金されないものを選んでいる。

## 7. 技術判断（理由つき）

| 判断 | 理由 | 捨てた案 |
|---|---|---|
| API Gateway HTTP API ＋ Lambda | 待機中は$0、JWT 認可が組み込み | EC2・Fargate の常時稼働（固定費） |
| DynamoDB | サーバーレスで待機中ほぼ$0。アクセスパターン（ユーザー → 所有権、アプリ → ビルド）が単純 | RDS / Aurora（最低でも月$20〜） |
| 静的生成（SSG）のストア | SEO・表示速度・費用。変更は承認時だけ | SSR（常時稼働か Lambda@Edge が必要） |
| アップロードはファイル単位、配信はチャンク単位 | マネージドのウイルス検査はファイル単位でしか使えない。プレイヤー向けの差分効率はチャンクで確保する | チャンク単位のアップロード（検査の前にファイルの組み立てが必要） |
| チャンクの名前空間はアプリ単位 | 署名 Cookie の範囲（`/apps/{app}/*`）と一致させ、他のゲームのデータを取得できないようにする | 全アプリ共通（重複排除は増えるが権限が粗い） |
| GuardDuty Malware Protection for S3 | 定義ファイルの更新・Lambda の上限・運用が不要。100GB まで | ClamAV の自前運用 |
| Stripe Connect（Express） | マーケットプレイスの分配、KYC、開発者向けダッシュボードがそろう | 販売代行（MoR）は他社商品の再販ができないことが多い |
| CDK ＋ CodePipeline V2（CDK Pipelines） | CodePipeline とクロスアカウントデプロイの統合が最も簡単 | OpenTofu（CodePipeline との統合を自前で書く必要がある） |
| アカウント分離 | 本番の権限・費用・事故を隔離する。Organizations は無料 | 1アカウント内で環境を分ける |

## 8. 未決事項（ご判断ください）

| # | 論点 | 選択肢 | 推奨 |
|---|---|---|---|
| D1 | **誰が販売者か**（消費税・特定商取引法の表示・返金責任） | (a) プラットフォームが販売者（destination charges、Steam 型）／(b) 開発者が販売者（direct charges、プラットフォームは手数料だけ） | (a)。ただし**税理士・弁護士の確認が必須**（インボイス、プラットフォーム課税の対象かどうか） |
| D2 | 返金ポリシー | (a) 購入から14日以内かつプレイ2時間未満（Launcher がプレイ時間を記録）／(b) 開発者の裁量／(c) 原則不可 | (a) |
| D3 | 開発者の登録料 | (a) あり（例：1アプリ数千円。悪質な登録の抑止）／(b) なし | 当初は (b)＋KYC と審査で抑止し、問題が出たら (a) |
| D4 | コード署名サービス | Azure Artifact Signing / DigiCert KeyLocker / SSL.com eSigner など | 費用と CI 連携で選定。AWS に同等のサービスは無い |
| D5 | 販売手数料率 | 例：10% / 15% / 20% | 事業計画で決める（構成には影響しない） |
| D6 | 帳簿・注文の保存期間 | 法定期間に従う | 税理士に確認 |

## 9. 今回の対象外（構成に後から追加できるもの）

レビュー・評価、ウィッシュリスト、フレンド、実績、クラウドセーブ、オンライン世界、Mod/UGC、クラッシュ・テレメトリの収集、海外販売・多言語、プラットフォーム側の GPU による AI 評価。追加しても、API モジュール・DynamoDB テーブル・EventBridge ルールが増えるだけで、構成の骨格は変わらない。

## 10. 不採用の案

EC2 / Fargate で control-plane API を常時稼働させる案は、固定費が価値に見合わないため不採用。

## 11. 出典

- GuardDuty Malware Protection for S3 の料金（2025年2月の値下げ）：https://aws.amazon.com/about-aws/whats-new/2025/02/amazon-guardduty-malware-protection-s3-price-reduction
- 同・ファイルサイズ上限 100GB：https://aws.amazon.com/about-aws/whats-new/2025/09/malware-protection-s3-file-size-archive-scanning-limits ／ https://docs.aws.amazon.com/guardduty/latest/ug/malware-protection-s3-quotas-guardduty.html
- CodePipeline の料金：https://aws.amazon.com/codepipeline/pricing/
- Cognito の料金：https://aws.amazon.com/cognito/pricing/
- Stripe Connect destination charges：https://docs.stripe.com/connect/destination-charges
