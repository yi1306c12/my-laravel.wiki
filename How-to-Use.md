# リモートリポジトリの作成

1. [my-laravel](https://github.com/yi1306c12/my-laravel)をフォーク、名前をつける
   - 今回は`hoge`とする

# laravelの設定

1. `cp .env.example .env`
   - .envファイルが必須なので
1. `docker compose exec app php artisan key:generate`
   - $APP_KEYが必須なので
1. `docker compose exec app php artisan migrate:fresh`
1. `chown www-data:www-data ./storage/ -R`
   - laravel.logなどを生成できるように

# DevContainerの設定

1. PHP Language FeatureをDisable(Workspace)
   - PHP Intelephenseと競合するため
   - [PHP Language Featuresを自動で無効化する #11
](https://github.com/yi1306c12/my-laravel/issues/11)