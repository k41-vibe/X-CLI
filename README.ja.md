[English](README.md) | 日本語

# Xcli

X (Twitter) のコマンドラインクライアントと端末 UI です。X の非公式な内部 GraphQL API を使っています。これは x.com の Web アプリが呼び出しているものと同じエンドポイントです。開発者アカウントも公式の API キーも要りません。

> ⚠️ **自己責任で使ってください。** 非公開 API を使った自動操作は X の利用規約に違反し、アカウントが凍結されることがあります。個人が少量を自分のために使う用途だけを想定しています。組み込みのレート制限は初期状態で有効になっているので、有効のままにしておいてください。

---

## 機能

CLI (スクリプトから使えます。`--json` の出力を自分のツールにパイプで渡せます)

- 投稿と削除 (画像や動画の添付、スレッドにも対応)
- いいね、リツイート、ブックマーク (取り消しも可)、引用、フォローとフォロー解除
- ミュートとブロック (取り消しも可)
- ホームのタイムライン (フォロー中とおすすめ)、任意のユーザーのプロフィールと投稿
- 検索 (話題、最新、ユーザー、メディア、リスト。`from:` や `min_faves:` の絞り込みに対応)
- いいね、ブックマーク、通知
- ダイレクトメッセージ: 受信箱、読む、送る、削除
- 会話と返信のスレッド
- メディア: URL の表示、端末内でのプレビュー、ダウンロード
- 読み取り系のコマンドはすべて `--json` で書き出せる

TUI (`xcli tui`): マウスで操作する端末 UI

- タブ: フォロー中、おすすめ、検索、通知、DM
- 投稿ごとのボタン: いいね、リツイート、ブックマーク、返信、引用、スレッド、メディア、削除
- 名前をクリックすると投稿者のプロフィールを開き、そこからフォロー、ミュート、ブロックができる
- 画像のインライン表示、引用の枠、無限スクロール、確認ダイアログ
- 起動時のロゴ表示
- 英語と日本語の UI: `xcli tui --en` で英語 (既定は日本語)
- 画面幅に合わせた表示: 狭い (モバイルの) 端末では操作ボタンを横にスクロールできる。写真のサムネイルは端末の幅に合わせて縮む
- 画像のインライン表示は任意で、既定では無効。`xcli config --images on` で有効にするか、起動ごとに `xcli tui --images` か `--no-images` を指定する

## 仕組み

- エンドポイント: `https://x.com/i/api/graphql/{queryId}/{Operation}`
- 認証: Web 版の公開 Bearer トークン、自分の `auth_token` と `ct0` の Cookie、`x-csrf-token`、`x-client-transaction-id`
- `x-client-transaction-id` は [XClientTransaction](https://github.com/iSarabjitDhiman/XClientTransaction) で生成する
- `queryId` と `features` は X のデプロイのたびに変わる。そのため `xcli sync` で公開 JS バンドルから取り直す。足りない `features` は API のエラー応答をもとに自動で補う

## インストール

```bash
pip install -e .
```

`requests`、`beautifulsoup4`、`XClientTransaction`、`Pillow`、`textual`、`rich-pixels` も一緒にインストールされます。

## 設定

認証情報は `~/.xcli/config.json` (リポジトリの外) にだけ保存します。コードに含まれる既定値は空です。最初に一度、自分の Cookie を設定してください。

1. Chrome で x.com を開き、DevTools (F12) の Application、Cookies、https://x.com の順に開きます
2. `auth_token` と `ct0` の値をコピーします
3. それを `~/.xcli/config.json` に貼り付けます

```json
{
  "auth_token": "<your auth_token>",
  "ct0": "<your ct0>",
  "lang": "ja",
  "min_interval_sec": 2.0
}
```

`auth_token` はセッションの認証情報です。パスワードと同じように扱い、コミットしたり人に渡したりしないでください。有効期間が長いので、期限が切れるまでこの作業は一度で済みます。`[認証エラー]` (auth error) が表示されたら更新してください。

## 使い方

```bash
xcli sync                          # queryId を更新 (初回や動かなくなったとき)
xcli whoami                        # 自分のハンドル

xcli post "hello"                  # 投稿
xcli post "with pics" --media a.jpg b.jpg
xcli thread "1/2" "2/2"            # スレッド
xcli quote <id> "nice"            # 引用ツイート
xcli delete <id>

xcli like <id>   / xcli unlike <id>
xcli rt <id>     / xcli unrt <id>
xcli bookmark <id> / xcli unbookmark <id>
xcli follow  <handle|id> / xcli unfollow <handle|id>
xcli mute    <handle|id> / xcli unmute   <handle|id>
xcli block   <handle|id> / xcli unblock  <handle|id>

xcli timeline -n 50 [--algo]       # フォロー中 (--algo でおすすめ)
xcli user <handle> --tweets
xcli search "query" --tab latest   # top/latest/people/media/lists
xcli likes <handle> / xcli bookmarks / xcli notifications
xcli conversation <id>             # 返信のスレッド
xcli media <id> [--show|--open|--download DIR]

xcli dms / xcli dm <handle> "text" / xcli dm-read <handle> / xcli dm-delete <msg_id>

xcli timeline --json | jq '.[].text'   # 書き出し、他のツールへのパイプ

xcli tui        # 端末 UI (日本語)
xcli tui --en   # 端末 UI (英語)
```

## ライセンス

[MIT](LICENSE) © 2026 k41-vibe

---

🤖 [Claude](https://www.anthropic.com/claude) (Anthropic) と共同で作りました。非公式 API の解析と、CLI および TUI の設計と実装を Claude と一緒に行いました。
