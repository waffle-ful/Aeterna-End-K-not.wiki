# BGM のカスタマイズ

ホストが自前の楽曲に差し替えられます。

- **場所**: `Among Us/BepInEx/resources/BGM/`（初回起動時に自動で作られます。隠しフォルダなので、エクスプローラーで「隠しファイル」を表示するか、パスを直接入力して開いてください）
- **対応形式**: `.ogg` / `.mp3` / `.wav`
- **対応スロット**: `menu` / `lobby` / `intask` / `climax` / `dead` / `meeting` / `result`

## 差し替えの手順

1. 上のフォルダに、鳴らしたい音声ファイルを置きます。
2. 同じフォルダに自動生成されている `bgm_config.example.jsonc` を **`bgm_config.json` にリネーム**します。
3. 中身を編集して、どのスロットでどのファイルを鳴らすかを書きます。

```jsonc
{
  "lobby": [
    { "file": "my_lobby_track1", "weight": 2, "title": "My Lobby Song", "author": "Artist A" },
    { "file": "my_lobby_track2", "weight": 1, "title": "Chill Vibes",   "author": "Artist B" }
  ],
  "intask": [
    { "file": "my_intask", "weight": 1, "title": "Focus Mode", "author": "Artist C" }
  ]
}
```

- `file` は**拡張子を除いたファイル名**です（`my_intask.ogg` なら `"my_intask"`）。
- `weight` は抽選の重みです。整数で指定し、大きいほど選ばれやすくなります（`0` は無効）。例えば `weight 3` と `weight 1` の 2 曲なら 75% / 25% の割合で選ばれます。
- `title` / `author` は、BGM 再生時に画面へ表示されるタイトル・作者表示です。
- **`bgm_config.json` に書いたスロットは、同梱 BGM を完全に置き換えます。** 書かなかったスロットは同梱 BGM のままです。

## スロットについて

| スロット | 鳴る場面 |
|---|---|
| `menu` | メインメニュー |
| `lobby` | ロビー |
| `intask` | ゲーム中（通常） |
| `climax` | ゲーム中（残り人数が少ないとき） |
| `dead` | 自分が死亡しているあいだ |
| `meeting` | 会議中 |
| `result` | リザルト画面 |

`dead` は曲を入れたときだけ有効になり、空なら死亡中も `intask` / `climax` が鳴り続けます。それ以外のスロットは、同梱 BGM が無く自分でも曲を入れていない場合、その場面が無音になります（初期状態では `meeting` が無音です）。

同梱 BGM のクレジットは [[Credits]] を参照してください。
