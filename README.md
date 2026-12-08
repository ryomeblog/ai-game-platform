# AI ゲームプラットフォーム（仮称）

**プレイヤーの PC でローカル LLM を動かすことを前提にした、ゲーム配信プラットフォームです。**
Steam のようなクライアント（Launcher）からゲームを起動すると、同じ PC 上で AI が動き出し、NPC との会話、NPC の判断、記憶、ゲーム世界の管理を担います。ゲーム開発者は、SDK をつなぐだけでこの AI を使えます。

> 状態：**構想・設計の段階**です。このリポジトリにあるのは企画・設計の文書と料金シミュレーターで、Launcher・AI Runtime・SDK の実装はまだありません。

## なぜ作るのか

AI を組み込んだゲームは、通常 LLM の API 料金とサーバー通信が前提になります。遊ばれるほど費用が増えるため、**売り切りのパッケージゲームとしては作りにくい**のが問題です。

このプラットフォームは、推論をクラウドではなく**プレイヤーの PC** で行います。

| 立場 | 得られるもの |
|---|---|
| ゲーム開発者 | API 料金も推論サーバーも持たずに、AI 前提のゲームを作って売れる。会話・行動・記憶・世界管理を SDK で使える |
| プレイヤー | AI が追加料金なし・オフラインで動く。会話やセーブは PC の外に出ない。モデルは複数のゲームで共有し、ディスクとダウンロードを節約する |
| プラットフォーム | ゲーム配信と AI の実行環境を一体で提供することが差別化になる |

ストアと配信は、この AI の実行環境をプレイヤーの PC に届け、ゲームとモデルを配るための手段です。

## 仕組み

```mermaid
flowchart LR
  subgraph PC["プレイヤーの PC（AI はすべてここで動く）"]
    L["Launcher<br/>ライブラリ・起動・監視"]
    G["ゲーム<br/>＋ AI Game SDK"]
    R["AI Runtime<br/>会話・行動・記憶・世界管理"]
    M[("ローカル LLM<br/>複数ゲームで共有")]
    D[("記憶・履歴<br/>ゲームごとに分離")]
    L -- "起動" --> G
    L -- "起動・監視" --> R
    G -- "127.0.0.1（PC 内の通信）" --> R
    R --> M
    R --> D
  end
  C["クラウド<br/>ストア・購入・配信"] -- "ゲーム・モデル・更新を配る" --> L
```

**クラウドは AI の実行に一切関わりません。** クラウドの役割は、ストア、購入、開発者向け機能、ファイルの配信だけです。

| 構成要素 | 役割 |
|---|---|
| **AI Runtime** | PC の性能を調べ、モデルを読み込み、推論の順番を管理する。NPC の記憶と世界の状態を扱う（llama.cpp / GGUF を候補） |
| **AI Game SDK** | ゲームから Runtime を呼ぶための部品。ゲームエンジンごとに薄いアダプターを用意する（Godot から始め、Unity・Unreal は後） |
| **Launcher** | ゲームのインストール・更新・起動と、Runtime の監視 |
| **ローカル LLM** | プラットフォームが配布元・ライセンス・内容を固定して管理する |
| **Store・開発者ポータル** | 購入、ストアページ、ビルドのアップロードと審査 |

AI Runtime はゲームの中に組み込まず、**別のプロセス**にします。AI が落ちてもゲームを巻き込まず、1つのモデルを複数のゲームで共有でき、SDK をエンジンごとに小さく作れるためです。

## ゲームを起動してから AI が動くまで

```mermaid
sequenceDiagram
  actor P as プレイヤー
  participant L as Launcher
  participant R as AI Runtime
  participant G as ゲーム＋SDK
  P->>L: ゲームを起動
  L->>R: Runtime を起動して状態を確認
  R->>R: GPU などを調べ、性能に合うモデルを読み込む
  L->>G: ゲームを起動（接続用の一時的な鍵を渡す）
  G->>R: 127.0.0.1 に接続し、世界の状態を渡す
  P->>G: NPC に話しかける
  G->>R: 会話を依頼
  R-->>G: 応答を少しずつ返す
  G->>R: 出来事を通知（例：狼を討伐した）
  R-->>G: 世界の変化を提案
  G->>G: 内容を検証してから反映
```

インストール時に Runtime とモデルは自動で準備されます。一度入れれば、オフラインでも遊べます。

## AI でできること

| 機能 | 内容 |
|---|---|
| **会話（Dialogue）** | NPC が人格と世界の知識を保ったまま、自由な言葉で会話する |
| **行動（Agent）** | NPC が目標と状況から、ゲームが許可した行動を選ぶ。移動や戦闘の毎フレームの処理は、従来のゲーム AI が担う |
| **記憶（Memory）** | 会話、人間関係、経験、感情を、ゲーム・セーブ・NPC ごとに覚える |
| **世界（World）** | 登場人物、場所、アイテム、経済、歴史などを構造化して持ち、必要な部分だけを AI に渡す |
| **クエスト（Quest）** | 既存の素材とルールから、状況に応じた依頼を作る |
| **世界の管理（Cardinal）** | 経済、生態系、イベント、難易度、物語を管理し、世界を変化させる |
| 音声（後期） | 音声認識・合成による会話 |

### 世界が自律的に変わる：Cardinal

```
狼を討伐する → 草食動物が増える → 農作物の被害で食料が不足する
  → 物価が上がる → 輸送の護衛クエストが生まれる → 交易の拠点ができる
```

因果関係はルールに基づくシミュレーションで保ち、LLM は妥当な展開を**提案**します。

**LLM の出力は提案にすぎず、確定させるのはゲームです。**

1. ゲームが世界の状態と出来事を Runtime に送る
2. Runtime がシミュレーションし、LLM が変化の案を作る
3. Runtime が、開発者の決めた上限の範囲内かを確認する
4. ゲームが最終確認をして反映する（拒否もできる）
5. 履歴を保存し、巻き戻せるようにする

提案の例（形式は案）：

```json
{
  "proposal_id": "p-001",
  "base_world_version": 12,
  "changes": [{ "type": "adjust_price", "item_id": "wheat", "multiplier": 1.2 }],
  "reason": "food shortage"
}
```

変化はそのプレイヤーのセーブデータの中だけに反映します。AI が任意のコードを実行したり、実行ファイルを書き換えたりすることはできません。最初の版では、設定値・価格・出現率と、クエスト・イベント・NPC の変更までを対象にします。

## 開発者の使い方

1. SDK をゲームに組み込む
2. **AI Pack**（NPC の人格や世界の定義）を書く
3. `agp.toml` に、必要な AI の能力と性能の段階を書く
4. 手元や CI で AI の振る舞いをテストする
5. CI からアップロードし、beta で確認してから公開する

### AI Pack：コードではなくデータで AI を定義する

| ファイル | 定義するもの |
|---|---|
| `personas/` | NPC の人格 |
| `world_schema.json` | 世界の構造 |
| `actions.json` | NPC が取れる行動と、その条件 |
| `cardinal/rules.yaml` | AI が変えてよい項目、上限、間隔 |
| `eval/` | AI の振る舞いを確かめるテストシナリオ |

AI Pack はゲーム本体と分けて配るので、**実行ファイルを更新せずに NPC や世界のルールを差し替えられます。**

### SDK が呼ぶ Runtime API（案）

| API | 役割 |
|---|---|
| `POST /v1/dialogue` | NPC との会話（応答を順次受け取る） |
| `POST /v1/agents/decisions` | NPC の行動の候補を得る |
| `PUT /v1/world/snapshot` | 世界の状態を渡す |
| `POST /v1/world/events` | 出来事を知らせる |
| `POST /v1/cardinal/proposals` | 世界の変化の提案を受け取る |
| `POST /v1/cardinal/proposals/{id}/result` | 適用・拒否の結果を返す |

一覧は [HANDOFF.md](docs/HANDOFF.md) §5.1。

### 必要な AI の指定

ゲームはモデル名ではなく、**能力と性能の段階**を指定します。

```toml
[runtime]
api = ">=1.0, <2.0"
min_tier = "lite"
recommended_tier = "standard"
capabilities = ["dialogue", "agent_action", "json_output"]
```

### テストと出荷

```
agp ai validate               AI Pack の形式を検査する
agp ai eval --tier lite       小さいモデルでシナリオを実行して評価する
agp build upload --wait       変わったファイルだけをアップロードする
agp release set --branch beta --build latest
```

LLM を含むテストは、応答を記録して再生するモックで、毎回同じ結果にできます。

## 性能の考え方

ゲームと AI が同じ GPU を使うため、**ゲームの描画を最優先**にします。空きメモリが減ったら AI の負荷を下げ、最後はルールに基づく応答に切り替えます。推論は会話を最優先にし、遠くの NPC はルールで動かします。

| 段階 | モデル規模の目安（量子化） |
|---|---|
| Lite | 0.5–1.5B |
| Standard | 2–4B |
| Advanced | 4–8B |
| Ultra | 7–14B |
| Extreme | 14–32B |

特定の GPU やメモリ量での動作は保証しません。AI の更新で既存のゲームが壊れないように、モデルは自動では差し替えません。

## まだ確かめていないこと

この仕組みが成り立つかは、次の PoC で確かめる必要があります。

| リスク | 確かめ方 |
|---|---|
| **ゲームと LLM が同じ GPU で共存できるか** | 性能の違う実機3台で、フレームレート、応答の速さ、メモリを測る |
| **小さいモデルが、決められた形式で行動を返せるか** | モデルの規模ごとに、形式を守る割合を比べる |

初期の目標案は、60FPS のゲームでフレーム時間の悪化を20%以内、会話の最初の応答を3秒以内です。推論エンジン、対応 GPU、使うモデルとそのライセンスは未決定です。

最初のデモは、Godot の小さな RPG「Living Village」（仮称）を予定しています。村の NPC と自由に会話でき、NPC が覚え、世界が変化します。

## インフラ構成図

ストア、購入、配信、開発者向け機能を支えるクラウド側の構成です（AI はここでは動きません）。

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
