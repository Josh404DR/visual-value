# Visual Value

[繁體中文](README.md) · [English](README.en.md) · [Bahasa Indonesia](README.id.md) · [简体中文](README.zh-CN.md) · **日本語**

ブランドコンサルタント、デザイナー、マーケティングチーム向けのオープンソースの Codex スキル集です。クライアントの素材からブランドガイドラインをまとめ、連続投稿を企画できます。Canva MCP を連携すると、デザインの制作や確認も行えます。

[ZIP をダウンロード](https://github.com/Josh404DR/visual-value/archive/refs/heads/main.zip) · [開発に参加](CONTRIBUTING.md) · [質問・提案](https://github.com/Josh404DR/visual-value/issues)

## 参考画像からデザインを展開する

- **Reference Match** — 参考の雰囲気に合わせて通常は1枚、比較用なら2枚
- **Creative Exploration** — 8種類のスタイルを個別の画像で提案
- **Campaign Series** — 選んだスタイルで指定がなければ6枚、通常は6–12枚

> $visual-value 1枚目が商品です。2枚目の逆光を参考に、Instagram投稿用に8案作ってください。返信は日本語、画像の見出しは英語でお願いします。

> 3番の光と7番の書体を組み合わせて、ストーリーズ用に4枚作ってください。

**クライアントへの質問例**

誰に届け、どんな行動を促したいですか？商品写真と参考画像、気に入った点、掲載先、サイズ、枚数、コピーの言語、必須素材、避けたい表現を教えてください。

## はじめに

ZIP をダウンロードして展開するか、次のコマンドを実行します。

```sh
git clone https://github.com/Josh404DR/visual-value.git
cd visual-value
```

商品写真を添えて「考えて」と伝えると、画像制作を優先します。必要な情報が足りないときだけ質問します。編集可能なデザインが必要になったら Canva に接続します。

`AGENTS.md` があるプロジェクトのルートフォルダーを Codex で開きます。次の例は、クライアントの資料や Canva アカウントがなくても試せます。

> $visual-value examples/print-club.md の架空ブランドを使って、SNS 用の画像を3枚企画してください。各画像の見出し、構図、撮影リスト、不足している情報をまとめてください。まだ画像は作成しないでください。

スキルが表示されない場合は、隠しフォルダー `.agents` が展開されていることを確認し、プロジェクトを開き直してください。下のリンク先の SKILL.md を直接読むよう Codex に依頼することもできます。

## 新しいブランドを登録する

> $visual-value インテリアデザインを手がける oak-room のブランドプロフィールを作成してください。対象はコンパクトな住宅のオーナーで、スムーズな生活動線を伝えたいです。追加で必要な資料も教えてください。

使用許可のある写真は `clients/oak-room/assets/` に、参考作品は `clients/oak-room/references/` に入れます。続けて次のように依頼できます。

> $visual-value oak-room の参考作品を分析し、観察した特徴と確定済みのルールを分けてください。ビジュアルの方向性を2案提案し、それぞれの利点と課題を説明してください。

> $poster-brief oak-room の確定済みガイドラインに沿って投稿を6件企画してください。制作一覧の保存先は `clients/oak-room/campaigns/spring/production.csv`

| Skill | 用途 |
|---|---|
| [visual-production](.agents/skills/visual-production/SKILL.md) | 商品写真から構図の異なる4:5の広告画像を標準で2枚制作（画像ツールが必要） |
| [visual-value](.agents/skills/visual-value/SKILL.md) | ブランド分析、顧客登録、ビジュアル戦略、修正履歴 |
| [poster-brief](.agents/skills/poster-brief/SKILL.md) | コピー、構図、シリーズ企画、制作一覧 |
| [canva-delivery](.agents/skills/canva-delivery/SKILL.md) | Canva での制作、プレビュー、検収、書き出し |

[業種別ガイド](industries/)は飲食、空間デザイン、美容、ソフトウェアに対応しています。その他の業種は汎用ガイドから始めてください。[テンプレート](templates/)には案件に応じて項目を追加できます。

## Canva との連携（任意）

Codex の MCP 設定で https://mcp.canva.com/mcp を使って Canva に接続し、ログイン後に対象のデザインを開けることを確認してください。利用できる機能はツールとアカウントの権限によって異なります。

> $canva-delivery oak-room の spring 制作一覧をもとに、指定のテンプレートと写真が使えるか確認してください。テンプレートのコピーで最初の1枚だけ作成し、プレビューを見せてください。続きは私の確認後に進めてください。

## データとライセンス

Git は既定で `clients/` と `outputs/` を無視します。この設定には暗号化、バックアップ、アクセス制御の機能はありません。AI や外部ツールにはクライアントが許可した素材だけを渡し、コミット前に `git diff --cached` を確認してください。公開の場では架空の例か使用許可を得た例だけを使ってください。

本プロジェクトは [MIT ライセンス](LICENSE)で公開しています。
