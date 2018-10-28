PotgreSQLへの接続情報を設定する。

```
host: localhost
user: postgres
password:
dbname: mastodon
port: 5432
```

上記の設定例はデフォルト値だが、完全に一致する場合は、db.yamlの作成自体不要。  
パスワードは空欄（trust認証）とする。