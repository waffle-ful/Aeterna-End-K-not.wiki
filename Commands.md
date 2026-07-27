# コマンド一覧

ホスト/モデレーター/全員が使えるチャットコマンドを **110 種類以上**実装しています。

ゲーム内で `/help` を実行すると、現在の状況（ロビー中／ゲーム中／死亡後 など）で使えるコマンドだけが絞り込んで表示されます。まずはこれを試すのが一番早いです。

## コマンドの分類

コマンドは権限ごとに分かれています。

- **全員が使用可能** — 誰でも実行できる基本コマンド（`/r` で役職確認、`/myrole` で自分の役職確認、`/help` でコマンド一覧、`/vs` でゲーム開始投票 など）
- **Mod クライアント限定** — End K not の DLL を導入したクライアントだけで使えるコマンド（`/achievements`、カスタムサウンド再生 など）。バニラクライアントから打っても無視されます。
- **ホスト限定 / ホスト・モデレーター限定 / ホスト・管理者限定 / ホスト・開発者限定** — ロビー運営に関わるコマンド（`/setrole`・`/revive` はホストでなくても開発者なら使えます）
- **役職コマンド・隠しコマンド** — 特定の役職を持っているときだけ機能するコマンド（`/negotiation`、`/qa` など）

## 権限早見表

:heavy_check_mark: 常に使用可 / :x: 使用不可 / :question: ホスト設定次第

権限は開発者（Dev）> 管理者（Admin）> モデレーター（Moderator）> VIP の順に上位を含みます（開発者は管理者・モデレーター・VIP 向けコマンドもすべて使えます）。

| コマンド | 一般プレイヤー | VIP | モデレーター | 管理者 | 開発者 | ホスト |
|---|---|---|---|---|---|---|
| /color, /rename, /tpin, /tpout | :question: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /ban, /kick | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /say | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /start | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /poll | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /mute | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /ds（draftstart） | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /gmpoll, /mpoll | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /fix | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /readycheck | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /exe | :x: | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /end | :x: | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /afkexempt | :x: | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /os（optionset） | :x: | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| /unmute | :x: | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| **/setrole, /revive** | :x: | :x: | :x: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| /cs（changesetting）, /kill, /addmod, /addvip, /addadmin など | :x: | :x: | :x: | :x: | :x: | :heavy_check_mark: |

`/setrole` と `/revive` だけは他と違い、管理者であっても非ホストでは使えず、**開発者タグを持つ人だけ**がホスト権限なしで使えます。

## 詳細な一覧

コマンドの全リスト（引数・実行タイミング・説明つき）はリポジトリの [`COMMANDS.md`](https://github.com/waffle-ful/Aeterna-End-K-not/blob/main/COMMANDS.md) にまとまっています。

## よく使うコマンド例

| コマンド | 説明 |
|---|---|
| `/help` | 今使えるコマンドの一覧を見る |
| `/r [役職名]` | 役職リスト、または特定の役職の説明を見る |
| `/myrole` (`/m`) | 自分の役職の説明・設定を見る |
| `/now` (`/n`) | 現在のオプション設定を見る |
| `/id` | 全プレイヤーの ID を見る |
| `/rolelist` (`/rl`) | 陣営ごと・サブカテゴリーごとの出現制限を見る |
