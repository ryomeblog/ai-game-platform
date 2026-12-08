# 00 会話の引き継ぎ資料（新しいチャットで最初に読むファイル）

作成：2026-12-05。2026-12-03〜05 のチャットで検討した内容を、別のチャット・別の担当者がそのまま続けられるようにまとめたものです。

---

## 0. 新しいチャットでの始め方

この zip を展開し、次の文と一緒にファイルを渡してください。

> 添付は AI ゲームプラットフォームの企画・設計パッケージです。まず `00_CONTEXT_HANDOFF.md` を読み、そこに書かれた順番で他のファイルを読んでから、§7「次にやること」の続きから進めてください。決定済みの事項は再検討せず、§5 の進め方の好みに従ってください。

読む順番：
1. **このファイル**（経緯・決定・好み・現状）
2. `DECISIONS_LOG.md`（全決定事項の時系列ログ。AWS 時代の決定と Cloudflare 案の決定の両方）
3. `infra/cloudflare/CLOUDFLARE_PLAN.md`（いま詰めている Cloudflare 案と、手数料率の試算）
4. `PLAN.md` → `ARCHITECTURE.md` → `infra/aws/AWS_INFRA.md` → `HANDOFF.md`（製品・アーキテクチャ・AWS 版の構成・開発タスク）

---

## 1. プロダクトの要点

- **何を作るか**：Steam／Epic Games Store に近い PC ゲームの配信プラットフォーム（ストア＋Launcher）。
- **価値の核**（ユーザー確定）：AI を組み込んだゲームは LLM の API 料金とサーバー通信が前提になり、売り切りのパッケージゲームとして作りにくい。このプラットフォームは**プレイヤーPCのクライアント内でローカル LLM（AI Runtime）を動かし、ゲームからは SDK でつなぐだけ**にする。開発者は API 料金も推論サーバーも持たずに AI 前提のゲームを作って売れる。
- **AI の用途の例**：NPC の会話、AI によるゲーム理解と NPC としての振る舞い、ゲーム世界の管理と自動更新（「Cardinal」と呼んでいる機能）。
- **ストア・配信は手段**：Runtime をプレイヤーPCに届け、ゲームとモデルを配るためのもの。
- **販売**：日本のみ・円建て。決済は Stripe（Checkout＋Connect）。

---

## 2. 会話の流れ（時系列）

| 日時 | ユーザーの依頼・発言 | 結果 |
|---|---|---|
| 12-03 | v0.1 の資料（PLAN／ARCHITECTURE／HANDOFF／README）を添付。「アーキテクチャは全くよくないので忘れて」。ゲームのアップロードや開発者の CI/CD も考慮して直してほしい | 資料を v0.2 に改訂（アップロード・CI/CD・配信物の3分類を追加） |
| 12-03 | AWS の構成図を料金を抑える前提で複数案 | A/B/C の3案を作成（のち破棄） |
| 12-03 | EC2／Fargate の役割は？検証は Lambda でできないか？control-plane API とは？ | 説明の上、ユーザー判断で**常時稼働の control-plane API を除外**（「コストの割に価値に結びつかない」）。参考案としてだけ残す（2026-12-08 に旧図を削除） |
| 12-03 | 購入（会員登録・決済）、インストール、サイト閲覧、開発者のアップロード、SDK ドキュメント、更新、ウイルス検査、ストアページの公開・修正、開発者 CI/CD（CodePipeline）まで**漏れなく**。指摘しなくて済むまで徹底的に。懸念があれば選択肢で質問 | 決済 Stripe Connect／ストアページは Web ポータル／CI/CD は両方／日本のみ円、を質問で確定。v0.4 と構成図 00〜05 を作成 |
| 12-03 | 1枚の構成図にならないか | `infra/aws_single.png` を作成 |
| 12-03 | 各リソースの用途を表にして md に反映 | `infra/aws/AWS_INFRA.md` §4.0（R01〜R66） |
| 12-03 | 線の引き方がインフラ構成図らしくない／プレイヤーもアクターとして描いてよい／横長に、アクターは左、運営は左か下 | 手配置の SVG で描き直し（直角の線・番号バッジ・凡例）。**「とても良い」と評価** |
| 12-03 | ストアで購入するインフラも描かれているか | 描かれていることを確認（P①〜） |
| 12-03 | Cloudflare で同じ構成を無料で運用できるか | 無料プランだけでは不可（検査・チャンク化・メール・認証・リクエスト数）。Workers Paid（月$5）なら可能 |
| 12-03 | 自作の Cloudflare 無料案（v0.5 案A の図）は無料でできるとのことだがどうか | 条件付きで成立（手作業、Resend 1日100通、Supabase の一時停止、R2 10GB、署名付き URL はキャッシュなし、Authenticode なし） |
| 12-03 | Supabase 認証を Cloudflare に変えたい。検査・チャンク化の手作業はきつい。メール・R2・Workers の超過課金とドメイン代は許容 | Workers Paid＋Containers で自動化する案を提示 |
| 12-03 | 署名も自動化したい | 署名を①配信物 ②Windows コード署名 ③開発者のゲーム に分けて説明 |
| 12-03 | **認証サーバーの自作だけは嫌。既存の認証（Google など）を使いたい**。署名は①で。ウイルススキャンは Workers を用意するしかない？ | Firebase Authentication を提案。検査は Containers に同居させれば追加費用ほぼなし |
| 12-03 | Containers＋ClamAV で。オフライン端末＋ハードウェアキーがわからない、自動化できないか | root 鍵を Google Cloud KMS に置き GitHub Actions（OIDC）で自動化する案 |
| 12-03 | KMS でよい。他に未決事項は？ | A1〜A11（インフラ・運用）、B1〜B8（事業・法務）、C（製品）を提示 |
| 12-03 | A は推奨で。B4 の手数料率は他サービスとの比較表で決めたい。B7 がわからない。他は記載どおり | 比較表と B7 の説明。推奨 10% |
| 12-03 | サーバ料金も合わせてシミュレートしたい。Steam・Epic の1本$100の登録料も考慮したい | シミュレーター `sim/index.html` を作成・公開 |
| 12-05 | ここまでを MD に | `infra/cloudflare/CLOUDFLARE_PLAN.md` |
| 12-05 | 全てを引き継げるファイルを zip に | この資料一式 |

---

## 3. いまの状態

| 成果物 | 状態 |
|---|---|
| PLAN.md（v0.3）／ARCHITECTURE.md（v0.4）／HANDOFF.md（v0.4） | **AWS 案を前提に書かれている。**製品・Runtime・SDK・AI Pack・CI/CD の設計はクラウドに依らず有効 |
| infra/aws/AWS_INFRA.md（v0.3.1）＋構成図 | **完成**（構成図・手順・リソース一覧 R01〜R66・費用 約$45〜65/月） |
| infra/cloudflare/CLOUDFLARE_PLAN.md（v0.1） | **詳細を詰めている案。**認証・検査・署名・A1〜A11・B は決定済み。構成図は 2026-12-08 に作成（`infra/cloudflare/cloudflare_single.drawio.png`）。リソース一覧はまだない |
| sim/index.html | 手数料・サーバー費用のシミュレーター（2026-12-08 から Cloudflare と AWS の両方を計算。公開ページは更新前の Cloudflare 版：https://claude.ai/artifact/Rc79ahM5PFvVqbMSqDRj7t 。公開範囲はユーザーのみ） |

**注意：AWS 案と Cloudflare 案のどちらを本採用にするか、ユーザーは明言していない。**会話の後半は Cloudflare 案（Workers Paid）を前提に決定を重ねており、費用も大幅に安い（月$5＋従量）ため、Cloudflare 案が有力。本採用が決まったら、PLAN／ARCHITECTURE／HANDOFF の AWS 依存部分（Cognito・API Gateway・DynamoDB・GuardDuty・Fargate・CloudFront 署名 Cookie・CodePipeline 等）を書き換える必要がある（§7）。

---

## 4. 決定事項の要約（詳細は DECISIONS_LOG.md）

- 常時稼働サーバーを持たない（control-plane API は除外）。
- 決済 Stripe Checkout＋Connect、日本のみ・円。プラットフォームが販売者（B1）。
- ストアページの編集は Web の開発者ポータル。CI/CD は運営・開発者の両方（開発者は GitHub Actions／CodePipeline など任意の CI）。
- 配信物は Game Build／AI Pack／Model の3種。内容アドレスのチャンク配信（FastCDC・zstd・SHA-256）、署名付き manifest、branches（internal／beta／public）。
- **Cloudflare 案**：Workers Paid、R2、D1、Queues、Workflows、Containers（ClamAV＋FastCDC）、Email Service、Cloudflare Access。
- 認証：Firebase Authentication（Google＋メール、開発者は TOTP 必須）。
- 署名：Ed25519（TUF 型）。root は Google Cloud KMS、release／timestamp は署名専用 Worker。
- チャンクは暗号化して公開、鍵は所有者にだけ渡す（A1）。1ファイル 4GB（A2）。
- 返金：14日以内かつプレイ2時間未満（B2）。開発者登録料なし（B3）。
- Windows コード署名はクローズドベータ中は入れず、一般公開前に導入（B7）。
- **未決**：B4 販売手数料率（推奨 10%）、タイトル登録料（無料か Steam 方式）、B8 ドメイン名、AWS／Cloudflare の本採用、C（製品側 ADR）。

---

## 5. ユーザーの進め方の好み（この案件で示されたもの）

- **徹底して漏れなく検討する。**「指摘しなくて済むまで徹底的に」。懸念や疑問があれば、止まらずに**選択肢と推奨を示して質問**する。
- **推奨を明示する。**ユーザーは「推奨でお願いします」と一括で決めることが多い。
- **既存のマネージドサービスを使う。**認証サーバーなど、自作は避ける。
- **手作業を避けて自動化する。**ウイルス検査・チャンク化・署名はすべて自動化の方向。人の操作は承認ボタン程度にとどめる。
- **費用は抑えたいが、従量の超過課金とドメイン代は許容。**
- **価値に結びつかないコストは削る**（control-plane API を外した判断）。
- **わからない用語は丁寧に説明する**（control-plane API、オフライン端末＋ハードウェアキー、B7 のコード署名を質問された）。
- **構成図の描き方**：世の中の標準的なインフラ構成図の描き方。横長、直角に曲げる線、番号バッジ＋凡例、アカウント・リージョン・VPC の入れ子。**プレイヤー・ゲーム開発者は左、運営は左下**。プレイヤーもアクターとして描く。
- **比較は表で**、判断はシミュレーションで（手数料率）。
- 回答は日本語。ターミナルに貼るコマンドには `#` のコメントを付けない（zsh でエラーになるため）。
- 価格・制限は**出典つき**で、確認できていない点は「未確認」と明記する。

---

## 6. ファイル一覧

文書内のパスは、`README.md`・`sim/` はプロジェクト直下から、それ以外は `docs/` からの相対です。

| パス | 内容 |
|---|---|
| `README.md` | 入口。両案の構成図とフォルダ構成 |
| `docs/00_CONTEXT_HANDOFF.md` | この資料 |
| `docs/DECISIONS_LOG.md` | 全決定事項の時系列ログ |
| `docs/PLAN.md` | 企画（ビジョン、利用者フロー、製品構成、配信物3種、AI 機能、Cardinal、Runtime、CI/CD、信頼と安全、ロードマップ、収益） |
| `docs/ARCHITECTURE.md` | アーキテクチャ（原則 P1〜P8、全体図、Runtime／SDK、AI Pack、配信物モデル、アップロード・検査、開発者 CI/CD、運営 CI/CD、Launcher、脅威） |
| `docs/HANDOFF.md` | 開発引継ぎ（リスク、モノレポ構成、タスク、API・manifest の契約案、ADR） |
| `docs/infra/aws/` | AWS 版：`AWS_INFRA.md`（手順、リソース一覧 R01〜R66、費用）と構成図 `aws_single.drawio.png` |
| `docs/infra/cloudflare/` | Cloudflare 版：`CLOUDFLARE_PLAN.md`（経緯・決定・未決・料金前提・試算）と構成図 `cloudflare_single.drawio.png` |
| `sim/index.html` | 手数料・サーバー費用シミュレーター（ブラウザで開くだけで動く） |

構成図は `.drawio.png`（参照用）と `.drawio.svg` の2形式。どちらも draw.io で編集できる。編集したら、もう一方も書き出し直す。

---

## 7. 次にやること

1. **B4 の手数料率とタイトル登録料を決める**（シミュレーターで確認。推奨は 10%、登録料は無料か「1本 ¥15,000・売上 ¥15万で相殺」）。決まったら PLAN.md §13 と `infra/cloudflare/CLOUDFLARE_PLAN.md` に反映。
2. **AWS 案と Cloudflare 案のどちらを本採用にするかを確認する。**
3. Cloudflare 案を採用するなら：
   - `infra/cloudflare/CLOUDFLARE_INFRA.md` を AWS_INFRA.md と同じ粒度で作る（フロー別手順、リソース一覧、費用）。
   - PLAN／ARCHITECTURE／HANDOFF の AWS 依存部分を書き換える（認証 Cognito→Firebase、API Gateway＋Lambda→Workers、DynamoDB→D1、GuardDuty＋Fargate→Containers、CloudFront 署名 Cookie→暗号化チャンク＋鍵配布、KMS→KMS root＋署名 Worker、CodePipeline→GitHub Actions＋wrangler、SES→Email Service など）。HANDOFF のタスク表とクラウド API 表も更新。
4. B8 ドメイン名を決める。
5. 有料販売の前：B1・B5 を税理士・弁護士に確認、B6 の規約類を作成、Stripe Connect の日本向け料金を確認。
6. 一般公開の前：B7 のコード署名サービスを選んで導入。
7. 並行して PoC：Runtime と SDK（HANDOFF のリスク R1〜R4 の順）。C の ADR（推論エンジン、対応 GPU、モデルのライセンス、SDK のライセンス、AI 生成内容の安全基準）を決める。
