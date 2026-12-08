# アーキテクチャ設計案 v0.4

状態：案 / 2026-12-03。
v0.4 の変更：ユーザー確定事項（決済＝Stripe Connect、開発者のストア編集＝Web ポータル、CI/CD＝運営と開発者の両方、販売＝日本のみ・円）を反映した。購入・アカウント・審査・SDK ドキュメントを加えた。**常時稼働のサーバーは持たない**方針は維持し、API は API Gateway＋Lambda（従量課金）とした。AWS の構成・手順・費用の正本は `infra/aws/AWS_INFRA.md` v0.3。

## 1. 価値と前提

- AI を組み込んだゲームは、通常 LLM の API 料金とサーバー通信が前提になり、**売り切りのパッケージゲームとしては作りにくい。**
- このプラットフォームでは、**推論をプレイヤーPCの AI Runtime で行う。** ゲームは SDK を通して `127.0.0.1` につなぐだけ。開発者は API 料金も推論サーバーも持たずに、AI を前提としたゲームを作れる。
- クラウドの役割は、**ストア（閲覧・購入）、開発者向け機能（ストアページ・ビルドのアップロード・審査）、ファイルの安全な配信**に限る。AI の実行にクラウドは関わらない。

## 2. 設計原則

- **P1 AI はプレイヤーPCで動かす。** ゲームの実行中にプラットフォームのクラウドと通信しない。オフラインでも動く。
- **P2 常時稼働のサーバーを持たない。** 静的ファイル（S3＋CloudFront）、リクエスト時に動く API（API Gateway＋Lambda＋DynamoDB）、イベント時に動く処理（EventBridge・Step Functions・Fargate Spot）だけで構成する。
- **P3 すべての配信物をコンテンツアドレスのチャンクで扱う。** ゲーム、AI Pack、モデル、Launcher・Runtime の更新を同じ仕組みで配る。
- **P4 ビルドは不変、リリースはポインタ。** 昇格・ロールバックは署名済みの `branches/*.json` を書き換えるだけ。
- **P5 信頼の起点は署名。** 鍵は KMS の外に出さない。Launcher は署名・有効期限・version の逆行を検証する。
- **P6 LLM の出力は提案にすぎない。** 確定させるのはゲーム。
- **P7 Runtime・モデル・SDK の更新は、既存ゲームを壊さないことを確認してから段階的に配る。**
- **P8 決済情報と本人確認は自前で持たない。** カード情報は Stripe Checkout、開発者の本人確認と振込は Stripe Connect に任せる。

## 3. 全体構成

AWS の構成図は `infra/aws/aws_single.drawio.png`、手順表は `infra/aws/AWS_INFRA.md` §3、リソースごとの用途は同 §4.0。論理的な関係は次のとおり。

```mermaid
flowchart LR
  P["プレイヤー（ブラウザ）"] --> STORE["ストア（静的生成）<br/>store."]
  P --> AUTH["Cognito"]
  STORE --> API["API Gateway + Lambda<br/>store・checkout・library"]
  API --> PAY["Stripe Checkout / Connect"]
  PAY -- "Webhook" --> API
  API --> DB[("DynamoDB")]
  D["開発者"] --> PORTAL["開発者ポータル<br/>partner."]
  D --> DOCS["SDK ドキュメント<br/>docs."]
  PORTAL --> API2["partner API"]
  API2 --> DB
  CI["開発者 CI<br/>GitHub Actions / CodePipeline"] --> CIAPI["ci API"]
  CI -- "署名付き PUT" --> IN[("build-incoming")]
  IN --> GD["GuardDuty<br/>ウイルス検査"]
  GD --> SF["Step Functions<br/>検査・Fargate でチャンク化・KMS 署名"]
  SF --> DIST[("dist")]
  ADMIN["運営コンソール<br/>admin."] --> API3["admin API<br/>審査・撤回・返金"]
  API3 --> GEN["ページ生成"] --> STORE
  DIST --> CDN["CloudFront cdn.<br/>署名 Cookie"]
  subgraph PC["プレイヤーPC（価値の中心）"]
    L["Launcher"] --> G["Game + SDK"]
    G -- "127.0.0.1" --> RT["AI Runtime"]
  end
  CDN --> L
  L --> API
```

## 4. ローカル実行（Runtime / SDK）— 価値の中心

```mermaid
flowchart TB
  L["Launcher"] -- "spawn + AGP_SESSION 環境変数" --> G["Game"]
  L -- "spawn / health / 再起動" --> RT["Runtime Supervisor"]
  RT --> S["Scheduler<br/>会話 > Agent > Cardinal"]
  S --> LS1["llama-server 子プロセス<br/>モデルA"]
  RT --> GOV["Resource Governor<br/>DXGI / NVML でVRAM・負荷"]
  RT --> DB1[("game_A.sqlite")]
  RT --> DB2[("game_B.sqlite")]
  G -- "127.0.0.1 HTTP + SSE<br/>Bearer セッション" --> RT
```

| コンポーネント | 責務 | 技術候補 |
|---|---|---|
| AI Runtime | ハードウェア検出、モデル管理（複数ゲームで共有）、推論スケジューリング、Memory / World / Cardinal、ゲームごとのデータ分離 | Rust、llama.cpp（`llama-server` 子プロセス）、GGUF、SQLite/FTS5 |
| SDK | Runtime API のエンジン別アダプター、ヘッドレス／モックモード | Godot（GDScript addon）→ C# → Unity / Unreal |
| Launcher | ライブラリ、インストール・差分更新、起動、Runtime の監視、自己更新 | Tauri + React/TS（UI）、Rust（配信・検証） |
| `agp-content` crate | チャンク化、ハッシュ、manifest、署名検証 | Rust。CLI・Lambda・Launcher で共用 |

- **セッショントークン**：Launcher が `game_id × save_id` にスコープした短命トークンを発行し、環境変数でゲームに渡す。
- **Runtime 単独モード（検討）**：Launcher を経由しないゲーム（他ストアで配信されたゲーム）が、SDK から Runtime を見つけて使う方法。普及の障壁を下げる。
- **loopback の脅威モデル**：防ぐ対象は、ブラウザ経由の攻撃（DNS rebinding、CSRF）とゲーム間の取り違え。`Host` ヘッダを検証し、Origin を拒否し、トークンを必須にする。
- **ゲームごとのデータ分離**：SQLite をゲームごとの別ファイルにし、キーは DPAPI で保護する。
- **プロセスを分ける理由**：クラッシュの隔離、モデルの共有、SDK をエンジンごとに薄く作れること。
- **リソース制御**：ゲームのフレーム時間を最優先にする。VRAM の残量に応じて、コンテキスト長・同時実行数・ティアを下げる。最後の手段として、ルールベースの応答に縮退する。
- **Runtime API の互換性**：`/v1` を固定し、追加は後方互換に限る。破壊的変更をするときは `/v2` を併存させ、旧メジャーは少なくとも12か月サポートする（案）。

## 5. AI Pack と Cardinal

- AI Pack＝`personas/`、`world_schema.json`、`actions.json`（各 Action の JSON Schema と前提条件）、`cardinal/rules.yaml`（変更してよい項目、上限、クールダウン）、`eval/`。**データのみ。コードは含めない。**
- Cardinal のループ：ゲームがスナップショット／イベントを送る → Runtime がルールでシミュレーションし、LLM が提案を作る → **Runtime が AI Pack の上限で一次検証** → **ゲームが最終検証し、トランザクションで適用** → 結果を報告 → 履歴とチェックポイントを保存する。
- 変化はセーブデータの中に閉じる。開発者の AI Pack 更新（ライブ運営）とは別の経路にする。
- **モデル更新**：ゲームは能力とティアを要求する。モデルの自動差し替えはせず、ゲームごとに承認済みのモデル集合を `models.json` で固定する。新モデルは opt-in で提供し、開発者が自分の CI で評価してから切り替える。

## 6. 配信物モデル

| 種類 | 中身 | 作る人 | 更新の重さ |
|---|---|---|---|
| Game Build | 実行ファイル、アセット | 開発者 | 完全な検査 |
| AI Pack | 人格、世界スキーマ、Action 定義、Cardinal ルール、評価シナリオ | 開発者 | スキーマ検査。バイナリを更新せずに差し替えられる |
| Model | GGUF、ライセンス、量子化情報 | 運営（運営コンソールで `models.json` を更新・署名） | 配布元・SHA-256・ライセンスを固定する |

- **Depot**（`windows-x64`、`ai-pack` など）／**Build**（不変）／**Branch**（`internal`・`beta`・`public`）／**Chunk**（FastCDC で平均1MiB程度、SHA-256、zstd）。
- **manifest**＝ファイル一覧 → チャンク参照。**`branches/{branch}.json`**＝Depot ごとの manifest ハッシュ、単調増加の `version`、有効期限。**`catalog.json`**＝掲載中のアプリの一覧。いずれも KMS 鍵で署名する（TUF の考え方）。

### S3 のキー配置

```text
build-incoming/{app_id}/files/{sha256}            開発者がアップロードしたファイル（GuardDuty で検査）
dist/apps/{app_id}/chunks/{sha256}                配信用チャンク（アプリ単位の名前空間）
dist/apps/{app_id}/manifests/{build_id}/{depot}.json
dist/apps/{app_id}/branches/{branch}.json         署名済み release index（TTL 60秒）
dist/client/{stable|beta}.json                    Launcher・Runtime の更新チャネル
dist/models/  dist/sdk/                           公開
dist/revocations.json                             撤回リスト（署名付き）
```

`/apps/*` は CloudFront の署名 Cookie（所有権のあるアプリの範囲だけ）が必要。

## 7. ビルド取り込み（アップロード）

手順と図は `infra/aws/AWS_INFRA.md` §3.3。要点は次のとおり。

- CI は OIDC（GitHub Actions）またはポータルで発行した API キー（CodePipeline / CodeBuild など）で ci API に認証する。
- **アップロードはファイル単位**（`files/{sha256}`）。未保有のファイルだけを署名付き URL で PUT する。マネージドのウイルス検査（GuardDuty Malware Protection for S3）がファイル単位で動くため、こうした。
- 全ファイルの検査が済み、commit された後に、Step Functions が構造・互換・AI Pack を検査する → Fargate Spot がハッシュを再計算し、チャンク化して manifest を作る → KMS で署名する。
- **配信はチャンク単位**なので、プレイヤーへの差分更新の効率は落ちない。

### 検査パイプライン

| # | 検査 | 内容 | 既定 |
|---|---|---|---|
| 1 | 整合性 | ハッシュ、サイズ、manifest の構文 | 必須 |
| 2 | 構造 | 起動ファイルの存在、PE ヘッダとアーキテクチャ、パスの正規化 | 必須 |
| 3 | マルウェア | GuardDuty Malware Protection for S3。全ファイル（1ファイル 100GB まで）。同じ SHA-256 は1回だけ検査 | 必須 |
| 4 | コード署名 | Authenticode の有無と有効性 | 警告 |
| 5 | Runtime 互換 | `agp.toml` の `runtime.api` 範囲 | 必須 |
| 6 | AI Pack 静的検査 | JSON Schema、Action 定義、Cardinal の上限、サイズ | 必須 |
| 7 | AI 評価 | **開発者の CI で `agp ai eval` を実行する**（プラットフォーム側の GPU 評価は行わない） | 開発者が設定 |
| 8 | 人手審査 | 初回の public 公開とストアページを運営コンソールで審査する | 初回 public とページの変更時は必須 |

ネイティブ実行ファイルは原理的にサンドボックス化できない。そのため、Stripe による本人確認（KYC）、ウイルス検査、審査、撤回（`revocations.json`）の組み合わせで担保する。

## 8. 開発者 CI/CD

### 8.1 `agp.toml`

```toml
[app]
id = "app_123"

[runtime]
api = ">=1.0, <2.0"
min_tier = "lite"
recommended_tier = "standard"
capabilities = ["dialogue", "agent_action", "json_output"]

[[depot]]
name = "windows-x64"
path = "build/windows"
os = "windows"
arch = "x64"
launch = { exe = "LivingVillage.exe" }

[[depot]]
name = "ai-pack"
kind = "ai_pack"
path = "ai"

[ai_pack]
schema = "ai-pack/1"
eval = ["ai/eval/*.yaml"]
min_action_validity = 0.98
```

### 8.2 CLI

| コマンド | 用途 |
|---|---|
| `agp init` | `agp.toml` の雛形作成 |
| `agp ai validate` | AI Pack の静的検査（Lambda と同じ検査コード） |
| `agp ai eval --tier lite` | 評価シナリオをヘッドレス Runtime で実行 |
| `agp runtime serve --headless` | 開発・CI 用のローカル Runtime（CPU、小モデル、または record/replay モック） |
| `agp build upload --wait` | 新規ファイルだけを PUT → commit → 検査・パッケージ化の結果を待つ |
| `agp release set --branch beta --build b_456` | internal / beta の切替（CI から可） |
| （ポータル） | public への公開・ロールバック（MFA 必須、初回は審査あり） |

### 8.3 認証

- **GitHub Actions / GitLab CI**：CI の OIDC トークンを ci API でプラットフォームの短命トークンに交換する（Trusted Publishing）。信頼する「リポジトリ × ブランチ/タグ × アプリ」はポータルで登録する。
- **CodePipeline / CodeBuild・Jenkins・手元 PC**：ポータルで発行した API キー（アプリ・権限・期限でスコープを絞り、ハッシュ化して保存する）。開発者は自分の Secrets Manager に保管する。
- **CI に許すのは internal / beta まで。** public への公開はポータル＋MFA で行う。

```yaml
name: release
on:
  push:
    tags: ["v*"]
permissions:
  id-token: write
  contents: read
jobs:
  ship:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/export_godot.ps1
      - uses: agp/setup-cli@v1
      - run: agp ai validate
      - run: agp ai eval --tier lite --replay ai/eval/recordings
      - run: agp build upload --wait
      - run: agp release set --branch beta --build latest
```

開発者の CodePipeline 向けの例（buildspec と、API キーを Secrets Manager から参照する設定）は SDK ドキュメントで提供する。

### 8.4 LLM を含むテスト

- ユニットテストは SDK のモックモード（record/replay）で、決定的に回す。
- AI 評価はシナリオの YAML（ワールドスナップショット＋入力＋アサーション）を CPU の Lite モデルで回す。`min_tier` での評価を既定で必須にする。

## 9. プラットフォーム自身の CI/CD

- モノレポ、トランクベース開発。Rust / TS / Godot の lint・test、依存監査、SBOM。
- Launcher・Runtime は Windows ランナーでビルドし、クラウド HSM 型のコード署名サービスで署名する（鍵をランナーに置かない）。
- **Launcher・Runtime の配布にも自前の配信の仕組みを使う**（`client/{stable,beta}.json`）。リング：`beta → stable`。stable は `rollout` の割合を指定して段階的に配る。
- インフラは AWS CDK で定義し、CodePipeline V2（CDK Pipelines）で tooling → staging → production にデプロイする。

## 10. 配信・インストール（Launcher）

1. `catalog.json`・`branches/{branch}.json`・manifest を取得し、署名・有効期限・version を検証する。`revocations.json` も確認する。
2. ローカルの manifest と比べ、無いチャンクだけを CloudFront から並列に取得する（再開可能、帯域制限あり）。
3. ハッシュを検証 → ステージング領域で組み立て → 原子的に切り替える。直前の manifest を残す。
4. モデルは `models.json` に従い、配布元から取得して SHA-256 を検証し、共有キャッシュに置く（参照カウントで GC）。
5. ログインと所有権の確認は、インストール・更新のときだけ必要になる（署名 Cookie）。オフラインでは署名付きチケット（例：30日）で起動でき、インストール済みのゲームと AI は動く。

## 11. クラウド実装

`infra/aws/AWS_INFRA.md` v0.3.1 を正本とする。全体の構成図は `infra/aws/aws_single.drawio.png`（1枚版）、**各リソースの用途は `infra/aws/AWS_INFRA.md` §4.0 のリソース一覧（R01〜R66）**。常時稼働サーバーなし。AWS の月額は約$45〜65（3環境の合計）＋配信量＋検査量。

## 12. セキュリティ（脅威と対策）

| 脅威 | 対策 |
|---|---|
| 悪意ある開発者のビルド | Stripe の KYC、GuardDuty による検査、初回の審査、`revocations.json` による撤回 |
| CI の認証情報の漏えい | OIDC の短命トークン、API キーのスコープと期限、public 公開は MFA、監査ログ |
| CDN・経路での改ざん | チャンクのハッシュ、署名済みの manifest / branches / catalog |
| 巻き戻し・凍結攻撃 | version の単調増加と有効期限 |
| Launcher 更新の乗っ取り | 同じ署名検証＋Authenticode、段階配信 |
| 決済の不正・改ざん | カード情報は扱わない（Stripe Checkout）、所有権は署名検証済みの Webhook でだけ付与、冪等 |
| アカウントの乗っ取り | 開発者・スタッフは MFA 必須、スタッフ用ユーザープールを分離、admin は WAF の IP 制限 |
| 他ゲームの AI データの読み取り | セッションスコープ、DB ファイルの分離、DPAPI |
| ブラウザ経由で Runtime を叩かれる | Host 検証、Origin 拒否、トークン必須 |
| プロンプトインジェクションによる権限外 Action | Action の許可リスト、JSON Schema、Runtime とゲームの二重検証 |
| 配信費の悪用（大量ダウンロード） | Budgets の通知、必要に応じて WAF のレート制限 |
| モデルのライセンス違反 | `models.json` で配布元・ライセンス・SHA-256 を固定。再配布不可のモデルは載せない |

## 13. 可観測性

- 運営：CloudWatch アラーム（Lambda のエラー、DLQ、Step Functions の失敗）→ SNS、CloudFront の標準ログ、CloudTrail の組織証跡、Budgets、Cost Anomaly Detection。
- 開発者：ポータルと CLI で見るビルドの検査結果、売上は Stripe Express ダッシュボード。クラッシュ・性能テレメトリは後続（オプトイン、本文なし、Lambda Function URL で受信）。

## 14. 参考

- TUF（The Update Framework）：https://theupdateframework.io/
- GitHub Actions OIDC と AWS：https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services
- FastCDC（内容定義チャンク化）
- llama.cpp：https://github.com/ggml-org/llama.cpp （採用前に対応 GPU とライセンスを再確認）
