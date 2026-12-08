# AIゲーム開発プラットフォーム 企画・設計パッケージ v0.5

## 価値の核

AI を組み込んだゲームは、通常 LLM の API 料金とサーバー通信が前提になり、パッケージゲームとして作りにくい。このプラットフォームは、**プレイヤーPCのクライアント内で AI を動かし、ゲームには SDK でつなぐだけ**にする。開発者は API 料金も推論サーバーも持たずに、AI 前提のゲームを作れる。

## インフラ構成図

**AWS 案と Cloudflare 案のどちらを本採用にするかは、まだ決まっていません。** 図の番号の意味は、各図の下の凡例を参照してください。

### Cloudflare 案

[![Cloudflare 版のインフラ構成図](docs/infra/cloudflare/cloudflare_single.drawio.png)](docs/infra/cloudflare/cloudflare_single.drawio.png)

詳細：[CLOUDFLARE_PLAN.md](docs/infra/cloudflare/CLOUDFLARE_PLAN.md)（破線の枠の四角と「想定」は、構成案に明記がなく仮定した部分）

### AWS 案

[![AWS 版のインフラ構成図](docs/infra/aws/aws_single.drawio.png)](docs/infra/aws/aws_single.drawio.png)

詳細：[AWS_INFRA.md](docs/infra/aws/AWS_INFRA.md)（リソースごとの用途は §4.0）

構成図は `.drawio.png`（この README などが参照）と、同じ内容の `.drawio.svg` があります。どちらも draw.io で開いて編集できますが、片方を編集しても、もう片方は自動では変わりません。`.drawio.png` を編集して、必要なら SVG を書き出し直してください。

## 料金シミュレーター

[sim/index.html](sim/index.html) をブラウザで開くと、販売手数料とサーバー費用を Cloudflare・AWS の両方で計算できます。

## フォルダ構成

```
.
├── README.md
├── docs/
│   ├── 00_CONTEXT_HANDOFF.md
│   ├── DECISIONS_LOG.md
│   ├── PLAN.md
│   ├── ARCHITECTURE.md
│   ├── HANDOFF.md
│   └── infra/
│       ├── aws/
│       └── cloudflare/
└── sim/
    └── index.html
```

## 読む順番

1. [00_CONTEXT_HANDOFF.md](docs/00_CONTEXT_HANDOFF.md)：会話の引き継ぎ（最初に読む）
2. [DECISIONS_LOG.md](docs/DECISIONS_LOG.md)：決定事項
3. [CLOUDFLARE_PLAN.md](docs/infra/cloudflare/CLOUDFLARE_PLAN.md)：Cloudflare 案
4. [PLAN.md](docs/PLAN.md)：企画
5. [ARCHITECTURE.md](docs/ARCHITECTURE.md)：アーキテクチャ（AWS 前提）
6. [AWS_INFRA.md](docs/infra/aws/AWS_INFRA.md)：AWS 案
7. [HANDOFF.md](docs/HANDOFF.md)：開発タスク

## 変更履歴

- 2026-12-08：文書を `docs/` にまとめ、インフラ資料を `docs/infra/aws`・`docs/infra/cloudflare` に分けた。Cloudflare 版の構成図を追加し、シミュレーターを両案の計算に対応させた。旧版の図と原本は削除した。
- v0.5：Cloudflare 構成案の検討結果・決定事項（認証 Firebase、Containers＋ClamAV、KMS root の Ed25519 署名、A1〜A11・B1〜B8）と、手数料率のシミュレーション結果をまとめた。会話の引き継ぎ資料と決定事項ログを追加した。
- v0.4.1：AWS のリソース一覧と用途を追加。1枚版の構成図を AWS の標準的な描き方（横長・直角の線・アクターは左）に描き直した。
- v0.4：購入（Stripe Connect）、会員登録（Cognito）、開発者ポータル、ストアページの審査・公開、SDK ドキュメントサイト、ウイルス検査（GuardDuty）、開発者 CI、運営 CI/CD を構成に加えた。
- v0.3：常時稼働の control-plane API を主構成から外した。
- v0.2：開発者のアップロードと CI/CD、配信物の3分類（Game Build / AI Pack / Model）を追加した。
