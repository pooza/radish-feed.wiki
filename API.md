## GET /feed/v1.1/account/アカウント名

起動後に、設置先サーバに対して以下のGETを行うことで、Atom 1.0形式の個人フィードを取得できる。
（IFTTT等からツイートを行うソースとしての用途を想定したもの）  
設置先サーバを `mstdn.example.com` 、対象ユーザーを `pooza` として。

```
https://mstdn.example.com/feed/v1.1/account/pooza
```

この例では、 [[/entries/default|local.yaml#entriesdefault]] で設定したエントリー数が使用される。  
もし `pooza` が実在しないアカウント（又は鍵アカウント、停止中のアカウント）である場合は、 `404` を返す。  
また、出力されるフィードは、

- ブースト
- `@` を含む（メンション等）
- 投稿のプライバシーが指定より低い（デフォルトでは「未収載」以下）

であるトゥートを含まない。  
`tweetable=1&length=114&visibility=public` がデフォルト。

## GET /feed/v1.1/local

ローカルタイムラインのフィードをAtom 1.0形式で返す。  
出力されるフィードは、

- ブースト
- 鍵アカウントからのもの
- 停止中（無効）アカウントからのもの
- 投稿のプライバシーが指定より低い（デフォルトでは「未収載」以下）

であるトゥートを含まない。  
個人のタイムラインと異なり、 `@` を含むトゥート（メンション等）は含むことに注意。

`tweetable=0&visibility=public` がデフォルト。

## GET /about

リバースプロキシを設定しなければ一般ユーザーには公開されないが、
プログラム名とバージョン情報だけを含んだ、簡単なXML文書を出力する。  
また、DBへの接続を行い、失敗した時は `500` を返す。

設置先サーバにcurlがインストールされているなら、以下実行。

```
curl -i http://localhost:3001/about
```

以下、レスポンス例。

```
HTTP/1.1 200 OK
Content-Type: application/xml;charset=utf-8
Content-Length: 109
X-Content-Type-Options: nosniff
Connection: close
Server: thin

<?xml version='1.0' encoding='UTF-8'?><result><status>200</status><message>toot-feed 0.3.0</message></result>
```

監視用途を想定。 `200` を返すことを監視するとよいと思う。