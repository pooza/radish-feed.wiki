以下、設定例。

```
root_url: https://mstdn.example.com/
entries:
  max: 200
postgres:
  dsn: postgres://postgres:password@localhost:5432/mastodon
slack:
  hooks:
    - https://hooks.slack.com/services/xxxxx
    - https://discordapp.com/api/webhooks/xxxxx/slack
    - https://mstdn.example.com/mulukhiya/webhook/xxxx
tag:
  cacheable:
    - precure_fun
feed:
  minutes: 10
```

以下、YPath表記。

## /root_url

インスタンスのルートURL。  
省略した場合は設置環境から自動生成するが、正確でない場合が多いので、  
本番環境では明示的な指定を推奨。

## /tz_offset

タイムゾーン。例えば `JST-9` なら `9` を指定。省略した場合は設置環境から自動生成する。  
やむを得ない場合にのみ、明示的な指定を推奨。

## /entries/max

上限エントリー数。用途やサーバのスペックに合わせて。未指定時は`100`がデフォルト。

## /postgres/dsn

PostgreSQLへの接続情報を、DSN（URL）形式で記述。  
`postgres://ユーザー名:パスワード@ホスト名:ボート番号/データベース名`

## /slack/hooks/*

例外発生時の通知先。Slackのwebhookと互換性のあるURLを列挙。（省略可）  
拙作[モロヘイヤ](https://github.com/pooza/mulukhiya-toot-proxy)のwebhookも利用可。
Discordの場合は、末尾に `/slack` を加えることをお忘れなく。

## /tag/cacheable

`rake build` 時にキャッシュ生成を行う対象のハッシュタグ。
インスタンスのデフォルトハッシュタグと、利用頻度の高いタグを厳選して、列挙指定。

## /feed/minutes

キャッシュの有効期限を分単位で。
cronの実行間隔より、若干大きな値を指定。  
cronの実行が5分ごとなら、 `10` ぐらいが適当と思われる。