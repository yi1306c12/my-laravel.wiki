[docker4laravel](https://github.com/yi1306c12/docker4laravel)の解説。
情報が分散するのが嫌だったのでこちらに書いた。

基本的に
[Deployment - Laravel 11.x - The PHP Framework For Web Artisans](https://laravel.com/docs/11.x/deployment)
参照。

# app

## Dockerfile

公式曰く

>PHP >= 8.2

らしいので
[php:8.2-fpm-buster](https://hub.docker.com/layers/library/php/8.2-fpm-buster/images/sha256-165d7f1d596c8cf0c8a88af603d801e9c9ad0190b0781cf6530c1378648c8b6d?context=explore)
をベースに。

インストールの内容はよくわからない。とりあえずpgsqlへのアクセスと`npm run build`ができればいい。

## php.ini

よくわかっていないので現行のプロジェクトのものをコピペ。

# web

## nginx.conf

[nginx/conf/nginx\.conf at master · nginx/nginx](https://github.com/nginx/nginx/blob/master/conf/nginx.conf)
のコメントアウト部分とデフォルトのserverを削除したもの

## app.conf

解説(10.x): [Laravel公式サイトに記載してあるNginxのconfを超絶丁寧に読み解いていく \#PHP \- Qiita](https://qiita.com/michida/items/d5c0fc5096d80ce49229)

### `location = /favicon.ico`, `location = /robots.txt`

- VSCodeで構文解析の表示がおかしくなるので複数行に書き直し

### `location ~ \.php$`

- ポートで通信したいので`fastcgi_pass app:9000`に書き換え
