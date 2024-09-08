# リモートリポジトリの作成

1. [my-laravel](https://github.com/yi1306c12/my-laravel)をフォーク、名前をつける
   - 今回は`hoge`とする
1. [docker4laravel](https://github.com/yi1306c12/docker4laravel)をフォーク、名前をつける
   - 今回は`docker4hoge`とする
1. `docker4hoge`をクローン、./src/を`hoge`にする
   - `nano .gitmodule`
   - `git submodule sync && git submodule update`

# laravelの設定

1. `cp .env.example .env`
   - .envファイルが必須なので
1. `docker compose exec app php artisan key:generate`
   - $APP_KEYが必須なので
1. `docker compose exec app php artisan migrate:fresh`
1. `chown www-data:www-data ./storage/ -R`
   - laravel.logなどを生成できるように
