## GET /feed/v1.1/account/アカウント名

起動後に、設置先サーバに対して以下のGETを行うことで、Atom 1.0フィード
（IFTTT等からツイートを行うソースとしての用途を想定したもの）を取得できる。  
設置先サーバを mstdn.example.com 、対象ユーザーをpoozaとして。

```
https://mstdn.example.com/feed/v1.1/account/pooza
```

この例では、local.yamlで設定したエントリー数（未指定時デフォルト）が使用される。  
もしpoozaが実在しないアカウント（又は鍵アカウント）である場合は、エラーの
XML文書（ステータス404）を返す。  
また、出力されるフィードは、

- ブースト
- `@` を含む（メンション等）
- 投稿のプライバシーが指定より低い（デフォルトでは「未収載」以下）

であるトゥートを含まない。  
`tweetable=1&length=114&visibility=public` がデフォルト。（後述）

## GET /feed/v1.1/local

ローカルタイムラインのAtom 1.0フィードを返す。  
出力されるフィードは、

- ブースト
- 鍵アカウントからのもの
- 投稿のプライバシーが指定より低い（デフォルトでは「未収載」以下）

であるトゥートを含まない。  
個人のタイムラインと異なり、 `@` を含むトゥート（メンション等）は含むことに注意。

`tweetable=0&visibility=public` がデフォルト。（後述）

## GET /about

上記設定例ではリバースプロキシを設定していない為、一般ユーザーには公開されないが、
現状はプログラム名とバージョン情報だけを含んだ、簡単なXML文書を出力する。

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

監視用途を想定。200を返すことを監視するとよいと思う。