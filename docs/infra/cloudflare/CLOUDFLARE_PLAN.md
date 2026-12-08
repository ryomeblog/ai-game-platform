# Cloudflare 構成案 — 検討の経緯・決定事項・未決事項 v0.1

最終更新：2026-12-05

この文書は、AWS 案（`infra/aws/AWS_INFRA.md` v0.3.1）を Cloudflare 中心の構成に置き換えられるかを検討した結果をまとめたものです。料金・制限は 2026年12月時点で各社の公開ページから確認した値です。確定前に再確認してください。

---

## 1. 結論（要約）

| 項目 | 結論 |
|---|---|
| Cloudflare の無料プランだけで運用できるか | **できない。** ウイルス検査とビルドのチャンク化を自動で行えない |
| 採用する構成 | **Cloudflare Workers Paid（月$5）**＋従量の超過分。AWS 案（約$45〜65/月＋配信量）より大幅に安い |
| 認証 | **Firebase Authentication**（Google＋メール）。運営スタッフは **Cloudflare Access**（Google） |
| ウイルス検査・チャンク化 | **Workers Paid の Containers（ClamAV＋FastCDC）**を R2 イベント通知 → Queues → Workflows で自動実行 |
| 配信物の署名 | **Ed25519（TUF 型）**。root 鍵は **Google Cloud KMS**、release／timestamp 鍵は署名専用 Worker |
| Windows のコード署名 | クローズドベータの間は**入れない**。一般公開の前に導入 |
| 販売手数料率（B4） | **未決。推奨は 10%**（シミュレーターで試算済み。§7） |
| タイトル登録料 | **未決。**無料か「1本 ¥15,000・売上 ¥15万で相殺」の Steam 方式（§7.3） |

---

## 2. 検討の経緯

### 2.1 Cloudflare 無料プランで足りない機能

| 機能 | AWS 案での担当 | Cloudflare 無料プランでの状況 |
|---|---|---|
| アップロード時のウイルス検査 | GuardDuty Malware Protection for S3 | 代わりがない。WAF の malicious uploads detection は Enterprise の有料オプションで、50MB 超は検査対象外。ClamAV を動かす Containers は有料プランのみ |
| ビルドのチャンク化・SHA-256 再計算 | Fargate Spot | Workers 無料枠は 1リクエスト CPU 10ms・メモリ 128MB で GB 単位のファイルを処理できない |
| メール送信 | SES | Email Service は有料プランのみ（月3,000通込み） |
| 会員認証 | Cognito | 一般利用者向けの認証サービスがない |
| リクエスト数 | API Gateway＋Lambda | 無料枠は 1日10万。チャンクごとに Worker で認可すると数十インストールで枯渇 |

無料プランで足りるもの：R2（転送量無料）、D1、Queues、Workflows、静的アセット配信、無料 WAF、Stripe、GitHub Actions＋wrangler による運営 CI/CD。

### 2.2 添付の v0.5 案A（Cloudflare 無料・手作業中心）の評価

Cloudflare の利用料を $0 に抑える設計としては成立している。ただし次の条件付き。

- **費用が手作業と自前 PC に移っただけ。** ウイルス検査・チャンク化・署名・公開を運営が手で起動するため、開発者の CI からのデプロイが自動で完結しない。
- **規模が小さい間だけ無料。** 先に当たる制限は次のとおり。

| 先に当たる制限 | 無料枠 | 超えたとき |
|---|---|---|
| Resend（メール） | 1日100通・月3,000通（超過分は拒否され、再送されない） | Resend Pro 月$20、または Workers Paid |
| R2 容量 | 10GB | $0.015/GB・月 |
| Workers リクエスト | 1日10万 | Workers Paid |
| Supabase Auth | 5万 MAU。**無操作1週間で一時停止**、無料プロジェクトは2つまで | Pro プラン |

- **R2 の署名付き URL の注意**：`r2.cloudflarestorage.com` でしか使えずキャッシュを通らないため、チャンク1つごとに R2 の読み取り（Class B）が1回数えられる。2GB・1MB チャンクで1インストール約2,000回 → 無料枠で月5,000インストール前後が上限。
- **Windows のコード署名（Authenticode）が入っていない。**

判断：PoC や無料ゲーム中心のクローズドベータなら成立する。最初の課金先は Workers Paid（月$5）が最も効果が大きい。

### 2.3 方針転換

ユーザー判断（2026-12-03）：
- メール・R2・Workers の超過分の課金は許容する。ドメイン代も許容する。
- ウイルス検査・チャンク化の手作業は避けたい → 自動化する。
- 署名も自動化したい。
- **認証サーバーの自作は避け、既存の認証サービス（Google など）を使う。**

---

## 3. 確定した構成

### 3.1 認証

| 対象 | 方式 |
|---|---|
| プレイヤー・ゲーム開発者 | **Firebase Authentication**。ログインは Google＋メール。5万 MAU まで無料、超過は約 $0.0055/MAU |
| 開発者の MFA | **TOTP 必須**（Identity Platform へのアップグレードが必要。SMS MFA は従量課金なので使わない） |
| Workers 側の検証 | Firebase の ID トークン（JWT）を `firebase-auth-cloudflare-workers` で検証。自前の認証サーバーは持たない |
| Launcher のログイン | ブラウザでストアのログイン画面を開く → Firebase でログイン → 使い捨てコードを `localhost` で Launcher に返す → Worker で Firebase トークンに交換。書くのは受け渡し部分だけ |
| 運営スタッフ | **Cloudflare Access**（Google ログイン、50人まで無料） |

注意：ID トークンの検証は失効までは確認しない。public 公開・振込先変更などの重要操作では `auth_time` を見て再ログイン直後かを確認する。

### 3.2 ウイルス検査・チャンク化（自動）

1. 開発者の CI がファイル単位で R2 `incoming` に PUT する。
2. R2 の**イベント通知**（`object-create`）が Queue にメッセージを入れる。
3. CI が commit すると **Workflows** がビルド処理を開始する。
4. **Container（ClamAV＋FastCDC）**が R2 からファイルを1つずつ読み、検査とチャンク化をして `candidate` に書く。結果は D1 に記録。
5. Workflows が残りを進める：構造・AI Pack 検査 → manifest 生成 → 署名 → ready → ブランチ切替。

設計上のポイント：
- Containers の上限は 1インスタンス 4 vCPU・12GiB・ディスク 20GB。ビルド全体をディスクに置かず、ファイル単位で流す。
- ClamAV の定義ファイルは Cron Trigger で1日1回 freshclam → R2 に配置。コンテナは起動時に R2 から読む（公式ミラーの制限回避）。
- ClamAV は既知マルウェアの検出が中心で、市販製品より検出力は劣る。足りなければ実行ファイル（.exe・.dll）だけ外部 API で追加検査する。

採らなかった案：

| 案 | 結論 | 理由 |
|---|---|---|
| GitHub Actions を処理役にする | 不可 | GitHub の規約で、サーバーレスアプリケーションの一部としての利用が禁止 |
| AWS GuardDuty で検査だけ行う | 予備案 | 定義ファイル運用が不要。ただし AWS アカウント管理・検査料・S3→R2 転送料が増える |
| 外部検査 API（MetaDefender Cloud など） | 補助案 | 検出力は高いが、ファイルサイズ上限が 140MB／256MB／1GB+ の段階制。未公開ビルドを外部に送ることになる |

### 3.3 署名

署名には3種類あり、扱いが違う。

| 署名するもの | 方式 | 扱い |
|---|---|---|
| ① 配信物（manifest・branches・Launcher の自己更新） | Ed25519（TUF 型） | **確定・完全自動** |
| ② Launcher・Runtime の Windows コード署名（Authenticode） | クラウド HSM 型の署名サービス | **一般公開の前に導入**（B7） |
| ③ 開発者のゲームの実行ファイル | プラットフォームは署名しない | 改ざんは①で検出。開発者に自身のコード署名を推奨（SDK ドキュメントに記載） |

①の鍵の構成：

| 鍵 | 置き場所 | 署名するもの | 有効期限 | 人の作業 |
|---|---|---|---|---|
| **root** | **Google Cloud KMS**（専用プロジェクト、Ed25519、鍵は取り出せない） | 下の鍵の一覧 | 1年 | 期限更新は**自動**（GitHub Actions の定期実行）。鍵の入れ替えは **GitHub Environment で承認1回** |
| release | 署名専用 Worker（Workers Secrets） | manifest、`branches/*.json`、Launcher の更新情報 | 版ごと | なし（Workflows から自動） |
| timestamp | 同上 | 「最新はどれか」の宣言 | 24時間 | なし（Cron で付け直す） |

- GitHub Actions は保存した鍵を持たず、**OIDC＋Workload Identity 連携**の一時資格情報で KMS を呼ぶ。署名権限は「このリポジトリの main ブランチの `root-signing` environment」に限定する。
- 署名専用 Worker は公開ルートを持たず、サービスバインディング経由でだけ呼ばれる。D1 で「検査が通った」「公開権限がある」を確認してから署名し、監査ログを残す。
- Launcher は root 公開鍵を組み込み、`timestamp` → `branches` → `manifest` の順に署名・期限・版番号の増加を確認する。1つでも合わなければインストール・更新しない。
- release 鍵が漏れた場合：承認ボタンで root が新しい鍵の一覧に署名 → Launcher が次の更新確認で切り替える。
- root を Workers Secrets に置く完全自動化は**採らない**。Cloudflare アカウント1つの乗っ取りで全プレイヤーに偽アップデートを配れ、復旧もできなくなるため。
- KMS の費用は月数十円程度。

---

### 3.4 構成図

![Cloudflare 版の構成図](cloudflare_single.drawio.png)

図を描くために仮定した部分（本書で決めていないもの。要確認）：

- ストアページの生成と画像の処理を行う Worker、ストア画像を置く R2 `media`。ストア画像のウイルス検査の方法も未定。
- 検査後のチャンクを `candidate` から配信用の R2 `dist` へ移して公開すること。
- 運営 CI/CD の手動承認に GitHub Environment を使うこと。

---

## 4. 決定事項一覧

### A. インフラ・運用（すべて推奨案で確定・2026-12-03）

| # | 論点 | 決定 | 理由 |
|---|---|---|---|
| A1 | チャンク配信の認可 | **チャンクは暗号化して独自ドメインで公開し、復号の鍵は所有者にだけ Worker から渡す** | 署名付き URL はキャッシュが効かず、チャンクごとに R2 読み取り料がかかる。この方式ならキャッシュが効き、Worker も動かない |
| A2 | 1ファイルの上限 | **4GB** | Containers のディスク 20GB と ClamAV の検査サイズ上限。実測してから広げる |
| A3 | ClamAV が「疑わしい」と判定したとき | **運営が確認して判断＋開発者の異議申し立て** | ゲームは圧縮ツールやチート対策で誤検知されやすい |
| A4 | 取引メールの送信元 | **Cloudflare Email Service**（ベータ、月3,000通込み、超過 $0.35/1,000通） | Cloudflare で完結。会員登録の確認メールは Firebase が送る |
| A5 | ログイン方法 | **Google＋メール**、開発者は TOTP 必須 | |
| A6 | staging | **Cloudflare・Firebase・Google Cloud を別アカウント／別プロジェクト**、Stripe はテストモード | |
| A7 | root 鍵入れ替えの承認者 | **ユーザー本人**（人が増えたら2人に） | |
| A8 | 開発者ごとの容量・アップロード上限 | **アプリごとに上限を設ける** | 悪用時の費用膨張を防ぐ |
| A9 | R2 の誤削除・消失 | **メタデータを D1 と別の場所にバックアップ**。チャンクはビルドから再生成できるので元ビルドの保存期間を決める | |
| A10 | 公開後にマルウェアが見つかったとき | **撤回リストに署名して配る手順書（runbook）を作る** | 仕組みは設計済み。運用手順と連絡方法を決める |
| A11 | 監視アラートの通知先 | ユーザーが選ぶ | |

### B. 事業・法務

| # | 論点 | 状態 | 内容 |
|---|---|---|---|
| B1 | 誰が販売者か | 確定 | **プラットフォームが販売者（Steam 型）**。税理士・弁護士への確認が必須 |
| B2 | 返金ポリシー | 確定 | **購入から14日以内、かつプレイ2時間未満** |
| B3 | 開発者の登録料 | 確定 | **当初なし**。本人確認（Stripe）と審査で抑止。※開発者1人あたりの料金。タイトル1本あたりの登録料とは別（§7.3） |
| **B4** | **販売手数料率** | **未決** | 推奨 10%（§7） |
| B5 | 帳簿・注文の保存期間 | 確定 | 法定期間に従う（税理士に確認） |
| B6 | 利用規約・プライバシーポリシー・特商法表示 | 確定（作成待ち） | 未成年の購入の扱いもここで決める |
| B7 | Windows コード署名 | 確定 | **クローズドベータ中は入れず、一般公開前に導入**（§5） |
| B8 | ドメイン名 | 未定 | |

### C. 製品側（インフラとは別。HANDOFF の ADR）

推論エンジンと配布方式、対応 GPU と最低スペック、使うモデルと再配布ライセンス、SDK のライセンス、AI 生成内容の安全基準。PoC（Runtime と SDK）を進めながら決める。

---

## 5. B7：Windows のコード署名

- **目的**：Windows に「この Launcher は正規の発行元のもの」と示す。①の Ed25519 署名（Launcher が改ざんを検出する）とは役割が別。
- **署名しないと**：ブラウザでダウンロードしたインストーラーに「Windows によって PC が保護されました／発行元：不明」が出る。Smart App Control が有効な PC では起動がブロックされることがある。
- **対象**：Launcher・Runtime・自己更新プログラムだけ（ゲームは対象外）。
- **サービス**：Azure Artifact Signing（月$9.99）は日本の事業者が使えない。候補は **SSL.com eSigner**（OV 証明書 年$129＋署名回数に応じた利用料、GitHub Actions 連携の公式手順あり）、DigiCert KeyLocker など。**年額で数万円**の想定（以前の「月$10前後」は Azure 前提だったため訂正済み）。
- **運用**：リリース用タグが付いたときだけ GitHub Actions で Authenticode＋Ed25519 の両方を付ける。
- 証明書を入れても最初は警告が出ることがある（配布数に応じて評価が上がる）。EV 証明書の扱いは購入前に再確認する。
- **クローズドベータ中**：テスターに「詳細情報」→「実行」と案内する。

---

## 6. 料金の前提（2026年12月時点）

| サービス | 込み枠・単価 |
|---|---|
| Workers Paid | 月$5。リクエスト 1,000万込み（超過 $0.30/100万）、CPU 3,000万ms 込み（超過 $0.02/100万ms） |
| R2 | 保存 10GB 込み（超過 $0.015/GB・月）、書き込み 100万回込み（超過 $4.50/100万）、読み取り 1,000万回込み（超過 $0.36/100万）、**転送量無料** |
| D1 | 読み取り 250億行、書き込み 5,000万行込み |
| Queues | 100万操作込み（超過 $0.40/100万、1メッセージ約3操作） |
| Containers | 込み枠 375 vCPU分・25 GiB時・200 GB時。超過 CPU $0.000020/vCPU秒、メモリ $0.0000025/GiB秒、ディスク $0.00000007/GB秒 |
| Email Service | 月3,000通込み、超過 $0.35/1,000通（Paid のみ） |
| Cloudflare Access | 50ユーザーまで無料 |
| Firebase Authentication | 5万 MAU 無料、超過 約$0.0055/MAU |
| Google Cloud KMS | 鍵1つ＋署名回数。月数十円 |
| Stripe（日本） | 国内カード 3.6% |
| Stripe Connect | 海外一般料金：アクティブアカウント月$2＋送金 0.25%＋25¢。**日本向け料金は未確認** |

---

## 7. B4：販売手数料率とタイトル登録料のシミュレーション

シミュレーター：`sim/index.html`（公開ページ：https://claude.ai/artifact/Rc79ahM5PFvVqbMSqDRj7t ）

### 7.1 他ストアとの比較

| ストア | 手数料 | タイトル登録料 |
|---|---|---|
| Steam | 30%（1タイトル $1,000万超は 25%、$5,000万超は 20%） | 1本 $100。売上 $1,000 で相殺（返金なし） |
| Epic Games Store | 最初の $100万/製品/年は 0%、超過分 12% | 1本 $100（回収可能とされる） |
| Microsoft Store（PC ゲーム） | 12% | 個人・法人とも無料（2025〜2026年に廃止） |
| itch.io | 既定 10%（開発者が 0〜100% で設定） | 無料 |
| GOG | 30% 前後とされる（公式の現行値は未確認） | 公表なし |
| DLsite | 標準料率は未確認 | — |

相場は「大手 30%」と「新興 12%以下」に分かれる。

### 7.2 試算結果

**手数料の下限**：B1 でプラットフォームが販売者のため、Stripe の決済手数料（約3.6%）と Connect の手数料はプラットフォームが負担する。合わせて 4〜5% 前後かかるので、手数料はそれより高くする必要がある。

¥2,000 のゲーム1本あたり（Stripe 等を約4%と仮定）：

| 料率 | 手数料 | Stripe 等 | 手残り |
|---|---|---|---|
| 5% | ¥100 | ¥80 | ¥20 |
| **10%** | ¥200 | ¥80 | **¥120** |
| 12% | ¥240 | ¥80 | ¥160 |
| 15% | ¥300 | ¥80 | ¥220 |
| 30% | ¥600 | ¥80 | ¥520 |

**立ち上げ期の想定**（平均 ¥1,500 × 月2,000本、MAU 1万、公開 50タイトル、開発者 30人、返金率 3%）：

| 手数料率 | 月の手残り | 年間 | 損益分岐 |
|---|---|---|---|
| 0% | −¥126,630 | −¥1,519,561 | 到達しない |
| 5% | ¥5,973 | ¥71,680 | 月 1,336本 |
| 8% | ¥85,535 | ¥1,026,424 | 月 246本 |
| **10%** | **¥138,577** | **¥1,662,921** | **月 160本** |
| 12% | ¥191,618 | ¥2,299,417 | 月 118本 |
| 15% | ¥271,180 | ¥3,254,162 | 月 85本 |
| 20% | ¥403,784 | ¥4,845,403 | 月 58本 |
| 30% | ¥668,990 | ¥8,027,884 | 月 35本 |

10% のときの月のお金の流れ：売上（税抜・返金後）¥2,645,455 → 開発者へ ¥2,380,909 → 手数料収入 ¥264,545 → Stripe 決済 −¥108,000 → Connect −¥15,252 → サーバー −¥2,383 → ドメイン・署名 −¥333 → **手残り ¥138,577**。

読み取れること：
- **サーバー費用は月約¥2,700（売上の約0.1%）で、手数料率の判断にはほぼ影響しない。** Cloudflare は転送量が無料で込み枠が大きいため。
- 支出で大きいのは **Stripe の決済手数料（売上の約4%）**。
- 5% では手残りがほぼ出ない。**現実的な下限は 8〜10%。**

**推奨：10%**
- Epic・Microsoft の 12% より低く、後発として訴求しやすい。
- 「LLM の API 料金がかからない」価値と合わせ、「AI ゲームを出すなら一番安く済む場所」と打ち出せる。
- 後から「最初の ¥○○万までは 5%」のような段階制を加える余地を残せる。Epic のような 0% 枠は、決済手数料がプラットフォーム負担なので取れない。

### 7.3 タイトル登録料

- Steam・Epic の $100 は、収益源というより**粗悪な投稿を防ぐ仕組み**。
- 例：1本 ¥15,000・月5本なら収入は月約 ¥6.8万（税抜）増える。
- 選択肢：
  - **無料で始める**（初期は開発者を集めたい時期）
  - **Steam 方式**：1本 ¥15,000、売上 ¥15万で相殺
- B3（開発者登録料なし）は開発者1人あたりの料金なので、タイトル1本あたりの登録料とは独立に決められる。

### 7.4 シミュレーターの前提・未確認点

- 消費税は「税込価格から 10% を除いた額を売上とする」簡易計算（仕入税額控除などは考慮しない）。
- Stripe の手数料は返金しても戻らない前提。
- Stripe Connect の日本向け料金は未確認。開発者1人あたり月 ¥310（$2 相当）＋送金 0.25% で仮置き。
- D1・Queues・Workflows は込み枠内と仮定。チャンクは 1MB、Containers は 1 vCPU・4GiB・20GB、処理速度 40MB/秒で計算。
- 数値は例。確定前に各社の料金ページで再確認する。

---

## 8. 次にやること

1. **B4（手数料率）とタイトル登録料を決める** → PLAN.md・本書に反映する。
2. B8（ドメイン名）を決める。
3. 必要なら、Cloudflare 版のリソース一覧・手順表を作る（AWS_INFRA.md と同じ粒度）。
4. 有料販売の開始までに：B1・B5 を税理士・弁護士に確認、B6 の規約類を作成、Stripe Connect の日本向け料金を確認。
5. 一般公開の前に：B7 のコード署名サービスを最新料金で比較して導入。

---

## 参考資料

- Cloudflare：[Workers 料金](https://developers.cloudflare.com/workers/platform/pricing/)／[Workers 制限](https://developers.cloudflare.com/workers/platform/limits/)／[R2 料金](https://developers.cloudflare.com/r2/pricing/)／[R2 署名付き URL](https://developers.cloudflare.com/r2/api/s3/presigned-urls/)／[R2 イベント通知](https://developers.cloudflare.com/r2/buckets/event-notifications/)／[D1 料金](https://developers.cloudflare.com/d1/platform/pricing/)／[Containers 料金](https://developers.cloudflare.com/containers/pricing/)／[Containers 制限](https://developers.cloudflare.com/containers/platform-details/limits/)／[Email Service 料金](https://developers.cloudflare.com/email-service/platform/pricing/)／[Malicious uploads detection](https://developers.cloudflare.com/waf/detections/malicious-uploads/)／[Web Crypto](https://developers.cloudflare.com/workers/runtime-apis/web-crypto/)／[Zero Trust 料金](https://www.cloudflare.com/plans/sase-zero-trust.md)
- 認証：[Firebase 料金](https://firebase.google.com/pricing)／[Identity Platform 料金](https://cloud.google.com/identity-platform/pricing)／[Firebase TOTP MFA](https://firebase.google.com/docs/auth/web/totp-mfa)／[firebase-auth-cloudflare-workers](https://github.com/Code-Hex/firebase-auth-cloudflare-workers)
- 署名：[Cloud KMS アルゴリズム](https://docs.cloud.google.com/kms/docs/algorithms)／[Cloud KMS 料金](https://cloud.google.com/kms/pricing)／[Workload Identity Federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines)／[Artifact Signing の利用資格](https://learn.microsoft.com/azure/trusted-signing/quickstart)／[SSL.com eSigner 料金](https://ssl.com/guide/esigner-pricing-for-code-signing/)
- 規約：[GitHub 追加製品の利用規約](https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features)
- 旧案の比較対象：[Supabase 料金](https://supabase.com/pricing)／[Resend 制限](https://resend.com/docs/knowledge-base/account-quotas-and-limits)／[MetaDefender Cloud](https://metadefender.opswat.com/store)
- ストア：[Steam 登録料](https://partner.steamgames.com/doc/gettingstarted/appfee)／[Epic について](https://store.epicgames.com/en-US/about)／[Epic 収益分配](https://store.epicgames.com/distribution/revenue-programs/revenue-share)／[Microsoft Store 登録無料化](https://blogs.windows.com/windowsdeveloper/2025/09/10/free-developer-registration-for-individual-developers-on-microsoft-store/)／[itch.io](https://itch.io/updates/open-revenue-sharing)
- 決済：[Stripe 料金](https://stripe.com/en-jp/pricing)／[Stripe Connect 料金](https://stripe.com/en-jp/connect/pricing)
