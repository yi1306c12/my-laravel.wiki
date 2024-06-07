# PSR関連

[PHP Standard Recommendations](https://www.php-fig.org/psr/)(PSR)で定められている規約を更に限定する。
このページだけを読んでも実践できるように、PSRと同じ部分も一部記述する。

## PSR-1: Basic Coding Standard

### 2. Files

- PHPファイルは`<?php`から開始する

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

### 2. General

- 最終行は必ず空行にする
  - 終了タグ`?>`は記述しない
- 1行あたりだいたい120文字程度に収まるようにする
  - 80文字を超えるときは複数行に分けたほうが良い
- 行末がスペースにならないようにする
- インデントはスペース4文字
  - `\t`は使わない
- 予約語（[keywords](https://www.php.net/manual/en/reserved.keywords.php)、[types](https://www.php.net/manual/en/reserved.other-reserved-words.php)）は小文字で書く
  - `integer`は`int`、`boolean`は`bool`を使う

### 3. Declare Statements, Namespace, and Import Statements

下記の順に書く。
コメントアウトした行は、PHPやPSRは想定しているが本規約では制限する書き方。

```php
<?php

/**
 * File-level docblock
 */

//declare(ticks=1);
//declare(encoding='ISO-8859-1');
//declare(strict_type=1);// PHP側からは利用せずエディタ側で指摘する

namespace Path\To\Directory;

use Some\Class\ClassA;
//use Some\Class\ClassB as B;// asは極力使わない
//use Some\Class\{ClassD, ClassE);// 複数行に分ける

use function Some\Function\functionA;
//use function Some\Function\{functionB, functionC}// 複数行に分ける

use const Some\Constant\CONSTANT_A;
//use const Some\Constant\{CONSTANT_B, CONSTANT_C, CONSTANT_D};// 複数行に分ける

/*
... additional PHP code ...
*/
(single blank line)
```