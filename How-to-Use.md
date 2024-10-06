# 基本的な設定

1. 空のリポジトリmy-appを作成
2. my-laravelでremoteにmy-appを追加
   - `git remote add my-app git@github.com:owner/my-app`
3. my-appにmy-laravelを転記
   - `git push -u my-app 11.x`
4. my-appをローカルにクローン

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