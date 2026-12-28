# Battle Brothers 日本語対応MOD

Battle Brothersのメニュー、イベント、契約、アイテム、パークなどを日本語で表示するMODです。日本語フォントも同梱しています。

> **日本語の文字を大きくするには**
>
> イベント本文やツールチップ、戦闘ログなど、12項目の文字サイズを個別に調整できます。
>
> ゲームのメニューで「MOD設定」→「Battle Brothers Japanese Translation」→「文字サイズ」を開きます。大きくしたい項目のスライダーを右に動かし、「保存」を押してください。

<img src="https://github.com/user-attachments/assets/27e6baae-47ff-45af-bfba-421c88b731f3" width="680" alt="日本語の名前と肩書を入力するゲーム画面">

## ダウンロード

[最新版の配布ページ](https://github.com/b22211d-cell/mod_battle_brothers_japanese_ime/releases/latest)の「Assets」から、**どちらか一方**のZIPをダウンロードしてください。

- **通常版** `mod_bb_vanilla_ja_○○.zip` は、ゲームを日本語で表示します。
- **IME補助同梱版** `mod_bb_vanilla_ja_○○_with_ime.zip` は、通常版に加え、名前・肩書・傭兵団名の入力時に変換中の文字を表示し、半角/全角キーの誤操作を防ぎます。

`○○` にはバージョン名が入ります。「Source code」はダウンロード不要です。

## 必要なMOD

- [Modern Hooks](https://www.nexusmods.com/battlebrothers/mods/685)
- [MSU](https://www.nexusmods.com/battlebrothers/mods/479) 1.6.0以上

Rosetta、stdlib、日本語フォントを本MODに同梱しています。

## 導入方法

ゲームを終了し、上記の前提MODを導入してから、Vortexまたは手動で日本語MODを入れてください。

**更新する場合**は、Vortexで旧版を無効にするか、手動で入れた旧版の日本語MODのZIPを `data` フォルダから外してください。

### Vortexを使用する場合

1. Vortexの「ゲーム」でBattle Brothersを管理対象にします。「Battle Brothers Support」の導入を求められたら、案内に従ってVortexを再起動してください。
2. ダウンロードしたZIPを**展開せずに**、下の画像の「ファイルをドロップ」欄へドラッグ＆ドロップします。
3. 日本語MODをインストールし、有効化してから「配置」を実行します。

<img src="https://github.com/user-attachments/assets/7e50a9e7-9ce9-4638-8a59-1f1bca45466f" width="760" alt="Vortexのファイルをドロップする場所">

**Vortexコレクションを使う場合**は、IME補助同梱版を手動で導入してください。コレクション経由ではIME補助の配置先の指定が反映されません。

<details>
<summary>Vortexでファイルが配置されない場合</summary>

ほかのMODも含めて、Vortexに「確認待ち」が残っていないか確認してください。ファイルが見当たらない、MODの中身が違うなどの確認画面で処理が止まることがあります。すべての確認を済ませてから、日本語MODを有効にして再度配置してください。

</details>

### 手動で導入する場合

Battle Brothersのゲームフォルダを開きます。下の画像のように `data` と `win32` が並んでいる場所です。

<img src="https://github.com/user-attachments/assets/5da88075-58c8-47a9-9cc1-dc846680219d" width="500" alt="ファイルを配置するフォルダ">

#### 通常版

ダウンロードしたZIPを**展開せずに**、ゲームフォルダ内の `data` に入れます。

#### IME補助同梱版

1. ファイル名が `_with_ime.zip` で終わる**外側のZIPだけ**を展開します。
2. 同梱の `README_IME.txt` を確認します。すでに `win32/version.dll` や別のASIローダーを使用している場合は、そのまま上書きしないでください。
3. 展開した `data` と `win32` をゲームフォルダにコピーし、同名のフォルダと統合します。**`data` 内の日本語MODのZIPは展開しないでください。**

ゲームを起動すると、IME補助が自動で立ち上がります。通常版のZIPを別に入れる必要はありません。

## 注意・不具合報告

他の日本語化MODと併用すると、翻訳やフォントが競合する可能性があります。他のMODが追加した文章は英語のままになる場合があります。

英語のままの箇所、表示の崩れ、不自然な訳、エラーを見つけた場合は、スクリーンショットを添えて[Issues](https://github.com/b22211d-cell/mod_battle_brothers_japanese_ime/issues)でお知らせください。

以下の匿名フォームでも報告を受け付けています。ログインやメールアドレスは不要です。
https://tally.so/r/q40lyG

noteでも機能を紹介しています。よければご覧ください。
https://note.com/kohama22211/n/n35a13306b8e5
