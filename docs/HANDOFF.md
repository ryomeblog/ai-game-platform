# 開発引継ぎ資料 v0.4

v0.4 の変更：購入（Stripe Connect）、アカウント（Cognito）、開発者ポータル、審査、SDK ドキュメント、運営 CI/CD（CodePipeline）を加えた。常時稼働サーバーなし（API Gateway＋Lambda＋DynamoDB）。正本は ARCHITECTURE v0.4 と infra/aws/AWS_INFRA.md v0.3。

## 1. 前提

PLAN.md、ARCHITECTURE.md、infra/aws/AWS_INFRA.md を参照（クラウドの各リソースが何のためにあるかは infra/aws/AWS_INFRA.md §4.0 のリソース一覧。P タスクで作るリソースはここの R 番号で指す）。本資料は企画から PoC に進むための案で、確定仕様ではない。**クラウドの本番リソースはまだ作らない。** ローカル（`docker compose` の MinIO＋Lambda 相当のスクリプト）と実機で縦断の動作を実証する。**最優先は Runtime と SDK（価値の中心）。**

## 2. 最初に潰すリスク（順番どおり）

| # | リスク | 確かめ方 |
|---|---|---|
| R1 | ゲームとLLMが同じGPUで共存できるか | 実機3台（低・中・高）で、FPS・TTFT・VRAM を計測 |
| R2 | 小さいモデルが Action の JSON Schema を守れるか | モデル規模別の準拠率。文法制約付きサンプリングの有無で比較 |
| R3 | チャンク配信が壊れないか | 中断、破損、電源断、撤回の注入テスト |
| R4 | 配信 egress のコスト | DAU × ダウンロードGB × 単価の試算表。モデルを配布元から直接取得できるか、ライセンスを確認 |

## 3. リポジトリ構成案（モノレポ）

```text
ai-game-platform/
  crates/agp-content/         # チャンク化・ハッシュ・manifest・署名検証（CLI/Worker/Launcherで共用）
  crates/agp-runtime-api/     # Runtime APIの型（OpenAPIから生成）
  apps/launcher/              # Tauri + React
  apps/developer-portal/
  apps/web-store/             # M4以降
  cli/agp/                    # 開発者CLI
  runtime/                    # Supervisor、Scheduler、Resource Governor、llama-server管理
  runtime/engines/{dialogue,agent,memory,world,quest,cardinal}/
  sdk/godot/
  sdk/mock/                   # record/replay
  functions/validate/         # Lambda：再ハッシュ・構造・互換・AI Pack 静的検査（CLI と同じ検査コード）
  functions/scan/             # Lambda：ClamAV（コンテナイメージ）
  functions/publish/          # Lambda：チャンク複製・manifest 署名・internal/beta 切替
  apps/web-store/             # 静的生成のテンプレート
  apps/web-partner/           # 開発者ポータル（SPA）
  apps/web-admin/             # 運営コンソール（SPA）
  docs/sdk/                   # SDK ドキュメント（静的サイト）
  services/api/               # Lambda：store / checkout / library / partner / ci / admin / webhooks
  schemas/                    # agp.toml, manifest, release-index, ai-pack, eval scenario（JSON Schema）
  ci/github-action/           # agp/setup-cli
  examples/living-village/    # agp.toml と AI Pack を含むデモ
  infrastructure/local/       # docker compose: minio, clamav, 検証・公開処理をローカルで実行するランナー
  infrastructure/cdk/         # AWS CDK（CodePipeline でデプロイ）
  tests/e2e/
  docs/adr/
```

## 4. マイルストーンとタスク

| ID | M | 優先 | 作業 | 完了条件 |
|---|---|---|---|---|
| K01 | M0 | P0 | `agp-content` crate | 同じ入力から同じチャンク列ができる。manifest の往復、署名検証、改ざんの検知をテストで確認 |
| K02 | M0 | P0 | スキーマ：`agp.toml` / manifest / release-index / AI Pack / 評価シナリオ | `schemas/` に JSON Schema。デモがこれを通る |
| K03 | M0 | P0 | Runtime API v1 の OpenAPI | §5.1 の全エンドポイント。SDK と Runtime の両方で契約テスト |
| A01 | M1-A | P0 | Runtime の起動・停止・health | Launcher から起動し、異常終了を検知。終了時に子プロセスを回収 |
| A02 | M1-A | P0 | 推論API | ストリーム、キャンセル、タイムアウト、キュー、OOM からの復帰 |
| A03 | M1-A | P0 | Godot SDK 最小版 | セッショントークン付きで会話。非同期応答 |
| A04 | M1-A | P0 | 実機計測（R1・R2） | レポートと、ADR-001/002/003 の下書き |
| B01 | M1-B | P0 | アップロード（ファイル単位・S3 互換への直接 PUT） | MinIO に `files/{sha256}` を PUT。中断しても再開できる。2回目は既存ファイルを送らない。commit で処理を開始 |
| B02 | M1-B | P0 | 検証・パッケージ化（整合・構造・チャンク化） | ハッシュの不一致や不正なパスで rejected になる。ローカルでも Fargate でも同じコードが動く |
| B03 | M1-B | P0 | 公開処理・署名・ブランチ | ローカル鍵の Signer。`branches/*.json` の version の単調増加、ロールバック |
| B04 | M1-B | P0 | Launcher のインストール・更新 | 差分取得、ハッシュ検証、原子的な切り替え。電源断を模したテストで旧版のまま残る |
| B05 | M1-B | P0 | 縦断 | CLI でアップロード → Launcher でインストール → 起動 → 会話 が1本で通る |
| D01 | M2 | P0 | `agp` CLI | init / ai validate / ai eval / build upload --wait / release set |
| D02 | M2 | P0 | CI 認証（OIDC トークン交換と API キー） | 登録外のリポジトリ・タグは拒否。API キーはスコープ外のアプリに使えない。CI からは public にできない。開発者の CodePipeline テンプレートで動作確認 |
| D03 | M2 | P0 | 検証：GuardDuty・互換・AI Pack 静的検査 | EICAR テストファイルで rejected になる。検査済みタグの無いオブジェクトは読めない。同じ SHA-256 は再検査しない |
| D04 | M2 | P0 | ヘッドレス Runtime と SDK モック | コンテナで起動。record/replay で決定的なテスト |
| D05 | M2 | P0 | `agp ai eval` | 準拠率をレポート。閾値を下回ると開発者の CI が失敗 |
| D06 | M2 | P1 | サンプルの GitHub Actions | living-village がタグ push で beta に届く |
| G01 | M3 | P0 | Memory | NPC・セーブごとの保存、再起動後の読込、削除。別ゲームのトークンを拒否 |
| G02 | M3 | P0 | Agent | JSON Schema 検証。許可された Action だけをゲーム側で実行 |
| G03 | M3 | P0 | World | スナップショットとイベントの登録、版管理 |
| G04 | M3 | P0 | Cardinal Lv.1〜2 | 提案、Runtime の一次検証、ゲームでの適用・拒否、履歴、巻き戻し |
| G05 | M3 | P0 | デモ | NPC3名の会話・記憶・世界の変化。AI Pack だけを更新して挙動が変わる |
| P01 | M4 | P1 | Cognito・開発者ポータル | 会員登録・メール確認・MFA。組織、アプリ、API キー、OIDC 信頼設定、ブランチ操作（public は MFA） |
| P02 | M4 | P1 | ストアページと審査 | 画像の検査・変換、下書き → 審査 → 承認 → 静的生成 → 無効化。修正時は差分だけ審査 |
| P03 | M4 | P1 | 購入・返金（Stripe Connect） | テストモードで、購入 → Webhook → 所有権 → 署名 Cookie → インストール。返金で所有権を取消。Webhook の重複を無視 |
| P06 | M4 | P1 | 運営 CI/CD | CodePipeline V2 で tooling → staging（E2E）→ 承認 → production。Lambda はカナリア。月額が試算の範囲内 |
| P04 | M4 | P1 | 撤回 | revocations.json に載ったビルドを Launcher が起動しない |
| P05 | M4 | P1 | Launcher・Runtime の自己更新 | client/{stable,beta}.json と rollout 割合による段階配信 |
| F01 | M5 | P1 | 有料販売の開始 | AWS_INFRA §8 の D1〜D6（販売者の立場・返金・税務）が決まってから本番モードに切り替える |

**M1-A と M1-B は並行して進める。** 配信の形（manifest、`agp.toml`、AI Pack）が後からAI機能を縛るので、AI だけを先に作り込まない。

## 5. 契約案（未確定）

### 5.1 Runtime API（ローカル、127.0.0.1）

| Method / Path | 役割 |
|---|---|
| GET /v1/health | 準備状態 |
| GET /v1/capabilities | 使える能力、ティア、制約 |
| POST /v1/sessions | Launcher がゲーム用のセッションを発行（管理トークンが必須） |
| POST /v1/dialogue | NPC 会話（SSE） |
| POST /v1/agents/decisions | Action 候補の生成 |
| POST /v1/world/events | 状態変化イベント |
| PUT /v1/world/snapshot | ゲームの正本のスナップショット |
| POST /v1/cardinal/proposals | 更新提案を取得 |
| POST /v1/cardinal/proposals/{id}/result | ゲームによる適用・拒否の結果 |
| DELETE /v1/saves/{id}/memory | 記憶の削除 |

全エンドポイント共通：`request_id`、`Idempotency-Key`、エラーコード、キャンセル。`game_id` / `save_id` はトークンと照合する。

### 5.2 クラウド API（API Gateway＋Lambda、すべて `/api` 以下）

| Method / Path | 役割 | 認可 |
|---|---|---|
| POST /checkout/sessions | Stripe Checkout セッションの作成 | プレイヤーの JWT |
| POST /library/claim | 無料ゲームの入手 | プレイヤーの JWT |
| GET /library | 所有しているゲーム | プレイヤーの JWT |
| POST /launcher/cookies | CloudFront 署名 Cookie とオフラインチケット | プレイヤーの JWT |
| POST /refunds | 返金申請 | プレイヤーの JWT |
| POST /webhooks/stripe | 決済・返金・Connect のイベント | Stripe 署名 |
| POST /partner/apps, PUT /partner/apps/{app}/page | アプリの作成、ストアページの下書き | 開発者の JWT＋MFA |
| POST /partner/apps/{app}/media | 画像アップロード用の署名付き URL | 開発者の JWT |
| POST /partner/apps/{app}/review | 審査の申請 | 開発者の JWT |
| POST /partner/connect/onboarding | Stripe Connect のオンボーディング URL | 開発者の JWT |
| POST /partner/apps/{app}/branches/public | public 公開・ロールバック | 開発者の JWT＋MFA |
| POST /ci/token | OIDC トークン → 短命トークン | CI の OIDC |
| POST /ci/builds | ビルドの作成（ファイル一覧）→ 未保有ファイルの署名付き URL | CI トークン / API キー |
| POST /ci/builds/{id}/commit, GET /ci/builds/{id} | commit、状態確認 | CI トークン / API キー |
| POST /ci/apps/{app}/branches/{internal or beta} | ブランチの切替 | CI トークン / API キー |
| POST /admin/reviews/{id}/approve など | 審査、撤回、返金、モデル登録 | スタッフの JWT＋IP 制限 |

### 5.3 manifest（署名エンベロープの payload）

```json
{
  "schema": "agp-manifest/1",
  "app_id": "app_123",
  "depot": "windows-x64",
  "build_id": "b_456",
  "files": [
    {
      "path": "LivingVillage.exe",
      "size": 73400320,
      "mode": "exec",
      "chunks": [{ "h": "sha256:9f2c...", "o": 0, "s": 1048576 }]
    }
  ],
  "total_size": 73400320
}
```

エンベロープ：`{ "payload": "<base64>", "key_id": "...", "sig": "..." }`。

### 5.4 Cardinal の提案（v0.1 から維持）

```json
{
  "proposal_id": "p-001",
  "base_world_version": 12,
  "changes": [{ "type": "adjust_price", "item_id": "wheat", "multiplier": 1.2 }],
  "reason": "food shortage"
}
```

ゲーム側の確認項目：許可された Action か、対象が存在するか、範囲内か、資源の制約、世界の版。確認したらトランザクションで反映する。再送されても二重に適用しない。外部に確定した取引には補償処理を設計する。

## 6. データの所有権

| 主体 | 正本 |
|---|---|
| ゲーム | world state、アイテム、移動、経済、クエスト |
| Runtime | モデルキャッシュ、推論キュー、NPC 記憶、提案の履歴 |
| Launcher | インストール済み manifest、チャンクキャッシュ、設定、オフラインチケット |
| DynamoDB | ユーザー、組織、アプリ、ストアページ、注文、所有権、ビルド、ブランチ、監査ログ |
| S3 dist | 公開済みのチャンク、署名済みの manifest・branches・models・revocations |
| Stripe | 決済、返金、開発者の本人確認・口座・振込 |
| ゲームサーバー（将来） | オンライン世界の正本 |

## 7. 品質・テスト

- **ユニット**：チャンクの決定性、manifest 署名、パスの正規化、スキーマ、Action 制約、記憶の分離。
- **契約**：Runtime API（OpenAPI）を SDK と Runtime の両側で検証。`agp.toml` と AI Pack はサーバーと CLI で同じ検査を使う。
- **E2E（配信）**：タグ push → Action → アップロード → 検査 → beta → Launcher 更新 → 起動 → 会話 → ポータルで public 公開 → ロールバック → Launcher が旧版に戻る。購入 → 返金 → 所有権の取消。
- **障害注入**：アップロードの中断・再開、チャンクの破損、ハッシュの偽装、電源断、撤回、期限切れの release index、version の逆行、オフラインチケットの期限切れ、OOM、モデル欠損、壊れた JSON、古い世界版、重複イベント。
- **セキュリティ**：別ゲームのトークンを拒否、未認証を拒否、DNS rebinding（不正な Host）を拒否、プロンプトインジェクションによる権限外 Action を拒否、開発者ロールで他人の prefix・published・public に書き込めない。
- **性能**：ゲーム単独と推論併用での FPS、TTFT p95、tokens/s、RAM/VRAM。初期の目標案：60FPS ゲームの p95 フレーム時間の悪化を20%以内、会話の初回応答 p95 を3秒以内（暖機済み）。実測で見直す。
- **CI**：Rust / TS / Godot の lint・test、依存監査、SBOM、Windows ビルドとコード署名（鍵はクラウドHSM）。

## 8. ADR（未決事項）

001 推論エンジンと配布方式、002 対応GPUと最低スペック、003 モデル選定と再配布ライセンス、004 SDK のライセンスと公開範囲、005 クラウドと CDN の選定（egress 試算が前提）、006 認証・決済（MoR）、007 オンライン Cardinal、008 AI生成内容の安全基準とレーティング、009 個人情報と保存期限、010 コストと SLO、011 チャンクサイズとハッシュ方式、012 開発者の本人確認と登録料、013 Runtime API とモデルのサポート期間。採否・理由・代替案・再検討条件を記録する。

## 9. 開発担当への開始指示

1. K01〜K03 で契約を固める（1週間程度を目安とし、完璧を求めない）。
2. M1-A（実機）と M1-B（ローカル配信）を並行して進め、B05 の縦断を最初のデモにする。
3. その後に CLI・CI 連携、Cardinal を足す。
4. クラウド固有の実装は ADR-005 の承認後に始める。常時稼働のサーバーは作らない（必要になったら AWS_INFRA §5 で判断する）。

## 10. 確認したいこと

- 「ユーザーのゲームのアップロード」は**開発者（プラットフォームの利用者）によるビルドのアップロード**と解釈した。プレイヤーによる Mod/UGC の投稿も含める場合は、別の取り込み経路（検査・権利処理・ゲームごとの許可）が必要になる。今はロードマップ6の扱い。
- 対象 OS は当面 Windows のみでよいか。
- 公開時の審査はどこまで人手で行うか（初回のみか、毎回か）。
- 有料販売を始める時期（MoR 採用の判断に影響する）。
