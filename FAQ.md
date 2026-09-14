# よくある質問 (FAQ)

### Q. 参加者も Mod を入れないといけませんか？

いいえ。**End K not はホスト専用 Mod** です。ロビーホストだけが導入すれば動作し、他の参加者はバニラクライアントのまま追加役職を楽しめます。

### Q. どうやって導入するのが一番かんたんですか？

[`EndKnotInstaller.exe`](https://github.com/waffle-ful/Aeterna-End-K-not/releases/latest/download/EndKnotInstaller.exe) をダウンロードして、Among Us を終了してから実行するだけです。Steam 版 / Epic 版はインストーラーが自動で判別します。手順の詳細は [[Installation]] に書いてあります。

### Q. インストーラーを実行したら Windows の青い警告が出ました

コード署名をしていない個人配布の exe には必ず出る警告で、ウイルスが見つかったという意味ではありません。「詳細情報」→「実行」で進められます。ファイルが本物か確認する方法は [[Installation]] に書いてあります。

### Q. バニラ（Mod なし）に戻したいです

`Among Us` フォルダ直下の `winhttp.dll` を `winhttp.dll.disabled` にリネームすると、完全に素の Among Us として起動します。戻すときは名前を元に戻すだけです。

### Q. アップデートしたら起動しなくなりました

`Among Us\BepInEx\interop\` フォルダを削除してから起動し直してください。古い interop が残っていると起動に失敗することがあります。

### Q. 公式サーバーでも使えますか？

使えます。公式サーバーとカスタムサーバーのどちらでも、機能に制限はありません。

### Q. Innersloth 公認の Mod ですか？

いいえ、非公式の個人フォークです。Among Us の開発元である Innersloth は一切関与していません。**この Mod の問題に関して Innersloth へ問い合わせないでください。**

### Q. 無料ですか？

はい。**GPL-3.0 の無料 Mod** です。機能に有料のものはなく、今後も作りません。寄付は一切必須ではありません。詳細は [`FUNDING.md`](https://github.com/waffle-ful/Aeterna-End-K-not/blob/main/FUNDING.md) を参照してください。

### Q. 不具合を見つけました。どこに報告すればいいですか？

[Discord](https://discord.gg/sEYAFzD3a) が一番早く反応が返ってきます。[GitHub Issues](https://github.com/waffle-ful/Aeterna-End-K-not/issues) でも報告できますが、確認が遅れる場合があります。

### Q. VOICEVOX の読み上げ音声を配信・録画で公開してもいいですか？

VOICEVOX と使用キャラクターのクレジット表記をすれば公開可能です。キャラクターごとに個別の利用規約があるため、必ず [VOICEVOX 利用規約](https://voicevox.hiroshiba.jp/term/)と各キャラクターの規約を確認してください。表記例やキャラクター一覧は [[Credits]] にまとめています。

### Q. BGM を自分の好きな曲に変えたい

[[BGM Customization]] を参照してください。

### Q. 開発に参加したい / コードを見たい

ソースコードは GPL-3.0 で全公開されています。貢献方法は [`CONTRIBUTING.md`](https://github.com/waffle-ful/Aeterna-End-K-not/blob/main/CONTRIBUTING.md) を参照してください。

### Q. まだ答えが見つかりません

[Discord](https://discord.gg/sEYAFzD3a) で質問してください。
