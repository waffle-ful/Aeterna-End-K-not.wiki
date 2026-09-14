# インストール

End K not は **ホスト専用 Mod** です。ロビーホストだけが導入すれば動作し、他の参加者は何もインストールする必要がありません。

## インストーラーで導入（いちばんかんたん・推奨）

1. **[`EndKnotInstaller.exe` をダウンロード](https://github.com/waffle-ful/Aeterna-End-K-not/releases/latest/download/EndKnotInstaller.exe)**
2. **Among Us を完全に終了して**から実行
3. Steam 版 / Epic 版を自動判別して、導入まで全部やってくれます（更新も同じ手順）

### Windows の青い警告が出たときは

インストーラーはコード署名をしていないため、初回実行時に「**WindowsによってPCが保護されました**」という青い画面が出ます。署名のない個人配布の exe には必ず出る警告で、ウイルスが見つかったという意味ではありません。

1. 「**詳細情報**」をクリック
2. 出てきた「**実行**」ボタンをクリック

心配な方は、実行前にファイルが本物か確認できます。PowerShell で次を実行してください。

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\EndKnotInstaller.exe"
```

表示された値が [リリースページ](https://github.com/waffle-ful/Aeterna-End-K-not/releases/latest) の `EndKnotInstaller.exe` の横に載っている `sha256:` と一致すれば、改変されていない配布物です。

exe を実行したくない場合は、下の「zip を手動展開して導入」でも同じものが入ります。

## zip を手動展開して導入

1. [Releases](https://github.com/waffle-ful/Aeterna-End-K-not/releases) から、お使いのストア版の zip をダウンロード
   - Steam 版 : `EndKnot-<バージョン>_Steam.zip`
   - Epic 版 : `EndKnot-<バージョン>_Epic.zip`
2. **Among Us を完全に終了する**
3. zip の中身**すべて**を Among Us のインストールフォルダに上書き展開
   - Steam : `<Steam>\steamapps\common\Among Us\`
   - Epic : `C:\Program Files\Epic Games\AmongUs\`
4. Among Us を起動

zip には BepInEx 本体・設定ファイル・カスタムリージョン追加 Mod が入っているので、これだけで導入は終わりです。

> [!IMPORTANT]
> **バージョンアップ時は `Among Us\BepInEx\interop\` フォルダを削除**してから上書きしてください。古い interop が残っていると起動に失敗することがあります。

## DLL だけ差し替える（既に導入済みの方向け）

すでに End K not を導入していて更新するだけなら、Releases の `EndKnot.dll` を `Among Us\BepInEx\plugins\` に上書きし、`Among Us\BepInEx\interop\` を削除してください。

## バニラ（Mod なし）に戻したいとき

`Among Us` フォルダ直下の `winhttp.dll` を `winhttp.dll.disabled` にリネームすると、Mod が完全に無効化されて素の Among Us として起動します。戻すときは名前を元に戻すだけです。

## 対応環境

- **プラットフォーム**: Steam / Epic Games（Windows）
- **対応 Among Us バージョン**: リリースごとに固定です（[Releases](https://github.com/waffle-ful/Aeterna-End-K-not/releases) に記載）
- **参加側**: Mod 不要（バニラクライアントのままで参加可能）。公式サーバー・カスタムサーバーどちらでもフルに動作します。

## 困ったときは

導入がうまくいかない場合は [[FAQ]] を確認するか、[Discord](https://discord.gg/sEYAFzD3a) で質問してください。
