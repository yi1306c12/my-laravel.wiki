# 前提

すべてのLaravelアプリが本リポジトリを雛形とする

# 規約

## 全般

### .envでの環境設定を行わない

- APP_DEBUG
- APP_KEY
- APP_NAME
- ...

## Eloquentモデル・migration

### DBクエリビルダは使用しない

N+1問題への対処は[Eager Loading](https://laravel.com/docs/11.x/eloquent-relationships#eager-loading)を使う。

### 必ずEloquentモデルにカラム情報を付与する

```php
<?php

namespace App\Models;

use App\Constants\PostCategory;
use Illuminate\Database\Eloquent\Factries\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use ...

/**
 * @property int $id
 * @property string $title 記事の題名
 * @property PostCategory $category 記事カテゴリ
 * @property-read Collection<Comment> $comments 記事へのコメント
 * @property-read User $user 投稿者
 * @property \Illuminate\Support\Carbon|null $created_at 作成日時
 * @property \Illuminate\Support\Carbon|null $updated_at 更新日時
 */
class Post extends Model
{
  use HasFactory;

  protected array $casts = [
    'category' => PostCategory::class,
    //'created_at' => 'immutable_datetime', // Carbonのままで良ければ不要
    //'updated_at' => 'immutable_datetime',
  ];

  protected array $guarded = [];

  public function comments(): HasMany
  {
    return $this->hasMany(Comment::class);
  }

  public function belongsTo(): BelongsTo
  {
    return $this->belongsTo(User::class);
  }
}
```

## ルーティング

### URLは必ずroute()を使って生成する



## Storage

（検討中）

# 参考

[使い倒し系Laravelコーディング規約 \- 小中規模案件を爆速で回す](https://no-hack-no.life/post/2022-07-17-laravel-coding-guideline/)