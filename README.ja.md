# mejirushi（目印ボード）

[English](README.md)

画像の「ここ」を、言葉で説明する代わりに指で示すための Claude Code スキルです。

Claude が画像を非公開のボード（データベースつきの Artifact ページ）に載せます。利用者は画像をクリックして番号つきの点の目印を、ドラッグして線の目印を置き、ひとことメモを書きます。Claude は目印の正確な位置とメモを読み、元画像をその位置で切り抜いて確かめ、ボード上の目印の下に返事を書きます。

3D の描画、UI の画面写真、イラスト、写真、図など、「この部分」を言葉より見せたほうが早い場面で使えます。

```mermaid
sequenceDiagram
  participant U as 利用者（ブラウザ）
  participant B as ボード（Artifact + db）
  participant C as Claude Code
  C->>B: ページと画像を公開し、画像の行を書く
  U->>B: 画像をクリック／ドラッグしてメモを書く
  C->>B: 目印を読む（画像 ID、x/y または線、メモ）
  C->>C: 元画像を目印の位置で切り抜く
  C->>B: 目印に返事を書く
  U->>B: 片づいたら「済」にする
```

## 前提

- Claude Code（CLI または Claude デスクトップアプリ）が claude.ai の **Pro / Max / Team / Enterprise** アカウントでサインインしていて、[Artifacts](https://code.claude.com/docs/en/artifacts) が使えること。API キーやクラウド事業者の認証、`claude -p` では Artifacts は使えません。
- アカウントで Artifact の runtime capability `db` と `user` が使えること。スキルはボードを作る前にこれを確かめ、使えなければその旨を伝えます。
- Claude が手元で画像の縮小と切り抜きをできること（Python の Pillow、ImageMagick、ffmpeg など）。

## 導入

plugin として入れる場合（シェルで実行）：

```bash
claude plugin marketplace add orangewk/mejirushi
```

```bash
claude plugin install mejirushi@orangewk
```

plugin の仕組みを使わずに個人スキルとして使う場合は、`skills/mejirushi/` を `~/.claude/skills/mejirushi/` に複製します。

## 使い方

普通の言葉で頼みます。たとえば：

- 「このプロジェクト用の目印ボードを作って、この 3 枚の描画を載せて」
- 「ボードに目印を置いた。読んで、それぞれ何の指摘だと思うか教えて」
- 「未処理の目印に、ボード上で返事を書いて」

ボード上の操作：

- 画像の上のボタンで、画像セットと画像を選びます。
- **クリック**で点の目印、**ドラッグ**で線の目印。メモを書いて Enter（または「保存」）。
- Claude の返事は目印の下に出ます。片づいたら「済」、要らなくなったら「消す」。Claude は利用者の目印を書き換えたり消したりしません。

ボードはプロジェクトごとに 1 つの URL を使い回し、画像を足していきます。Claude はボードのリンクとページの写しをプロジェクトの `.mejirushi/<ボード名>/` に置きます。ページの表示は、ブラウザの言語が日本語なら日本語、それ以外は英語です。

## データ

目印には、画像 ID、画像の幅・高さに対する 0〜1 の位置、線の場合は点の並び（平らな数列）、メモ、「済」の印、Claude の返事が入ります。詳しい構造は [skills/mejirushi/SKILL.md](skills/mejirushi/SKILL.md) にあります。

## 公開範囲

ボードは、ページの **Share** メニューで共有するまで本人だけが見られます。画像はその Artifact のファイルとして公開されるので、ボードを共有した相手には画像も見えます。ボード上のメモは Claude への指示ではなく、データとして扱われます。

## ライセンス

MIT。[LICENSE](LICENSE) を参照してください。
