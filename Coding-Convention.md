# PSR関連

[PHP Standard Recommendations](https://www.php-fig.org/psr/)(PSR)で定められている規約を更に限定する。
このページだけを読んでも実践できるように、PSRと同じ部分も一部記述する。

## PSR-1: Basic Coding Standard

### 2. Files

- PHPファイルは`<?php`から開始する。終了タグ`?>`は記述しない

### 3. Namespace and Class Names

- 名前空間名はディレクトリ名と一致するように書く
  - `app/models/Post.php`なら`App\Models`
- クラス名はPascalCaseで書く

### 4. Class Constants, Properties, and Method

|種類|書き方|
|---|---|
|Constants|SCREAMING_SNAKE_CASE|
|Properties|**camelCase**|
|Method|camelCase|

```php
<?php
namespace App\Models

class Post
{
    const string CONSTANT_EXAMPLE = 'constant';
    private int $propertyExample = 0;

    public function functionExample(): int
    {
      return 0;
    }
}
```

## PSR-12

