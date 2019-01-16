**1.4以降廃止の予定。**

PotgreSQLへの接続情報を設定する。
以下、設定例。

```
host: localhost
user: postgres
password:
dbname: mastodon
port: 5432
```

上記の例はデフォルト値だが、完全に一致する場合は、db.yamlの作成自体不要。  
パスワードは空欄（trust認証）とする。