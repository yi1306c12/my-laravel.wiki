# 全体

- `,`で区切る記述を複数行に分けるときは、最終行にも`,`をつける
  - 後ろに付け足す際、差分管理が見やすくなる
```php
class ClassName implements
    InterfaceA,
    InterfaceB,
{
    public function functionA(
        int $a,
        string $b,
    ): void {
        $c = [
            1,
            2,
        ];
    }
```


# PSR関連

[PHP Standard Recommendations](https://www.php-fig.org/psr/)(PSR)で定められている規約を更に限定する。
このページだけを読んでも実践できるように、PSRと同じ部分も一部記述する。
プログラム中でコメントアウトしている行は、PHPやPSRは想定しているが本規約では制限する書き方。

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

- 最終行は空行、終了タグ`?>`は書かない
- 1行あたりだいたい120文字程度に収まるようにする。80文字を超えるときは複数行に分けたほうが良い
- 行末がスペースにならないようにする
- インデントはスペース4文字。`\t`は使わない
- 予約語（[keywords](https://www.php.net/manual/en/reserved.keywords.php)、[types](https://www.php.net/manual/en/reserved.other-reserved-words.php)）は小文字で書く。`integer`は`int`、`boolean`は`bool`を使う

### 3. Declare Statements, Namespace, and Import Statements

下記の順に書く。

```php
<?php

/**
 * File-level docblock
 */

//declare(ticks=1);
//declare(encoding='ISO-8859-1');
//declare(strict_type=1);

namespace Path\To\Directory;

use Some\Class\ClassA;
use Some\Class\ClassB;
//use Some\Class\ClassA as A;
//use Some\Class\{ClassA, ClassB);

use function Some\Function\functionA;
//use function Some\Function\{functionB, functionC} // 複数行に分ける

use const Some\Constant\CONSTANT_A;
//use const Some\Constant\{CONSTANT_B, CONSTANT_C, CONSTANT_D};// 複数行に分ける

/*
... additional PHP code ...
*/
(single blank line)
```

- **`declare()`は使わない**
  - `tick`: 任意の箇所に任意の処理が挟まれるので副作用を捉えにくい。別の実装方法を探すべき
  - `encode`: ファイルごとにエンコードを分ける機会は無いはず
  - `strict_type`: 書き忘れるよりはIDEに任せたい
- `use`の並び順は`Class`、`function`、`const`それぞれでアルファベット順
- **ファイル外から呼ぶオブジェクトは必ず`use`する**、使用時に`Path\To\ClassA`として書かない
  - `use`されている数が凝集度を測る目安になる
- (`use` ~ )`as`は**極力使わない**
  - ファイルごとに別の名前をつけると読み手の誤解を招く
  - 2つのクラス名がかぶってしまった場合は避けられないので、`Module1ClassA`&`Module2ClassA`のようにする
- `use Path\To\{ClassA, ClassB}`は**複数行に分ける**
  - `use`されている数が凝集度を測る目安になる。1行1つでわかりやすくしておきたい

### 4. Classes, Properties, and Methods

```php
<?php

namespace Path\To\Directory;

use Path\To\OtherDirectory\ParentClass;
use Path\To\Interfaces\InterfaceA;
use Path\To\Interfaces\InterfaceB;
use Path\To\Traits\TraitA;

class ClassName extends ParentClass implements InterfaceA, InterfaceB
{
    use TraitA;

    const private CONSTANT = 1;

    private int $property;
    public readonly string $readonlyProperty;

    /**
     * Method-level docstring
     */
    public function $methodA(int $arg1, string &$arg2, array $arg3 = []): void
    {
        // ...
    }

    /**
     * Method-level docstring
     */
    public function $methodB(
        int $arg1,
        string &$arg2,
        array $arg3 = [],
    ): void {
        // ...
    }
}

```

- トレイト、定数、プロパティ、メソッドの順に書く
- 必ず`public`|`protected`|`private`を指定する
- 定数の接頭辞は以下の順に書く
  - `final`
  - `public`|`protected`|`private`
- プロパティの接頭辞は以下の順に書く
  - `abstract`|`final` 
  - `public`|`protected`|`private`
  - `static`|`readonly`
  - 型
  - 変数名
- メソッドの接頭辞は以下の順に書く
  - `abstract`|`final` 
  - `public`|`protected`|`private`
  - `static`
- **必ず引数・返り値の型を明示する**
- メソッド名と括弧の間は空けない
- コードブロックの開始を示す括弧は
  - メソッドの宣言が1行の場合は次の行に書く
  - メソッドの宣言が複数行の場合は*返り値の宣言を挟んで*同じ行に書く

```php
<?php

$test1 = function(int $arg1, string $arg2, array $arg3): void { return; )
$test1(1, 'test', [
    'a',
    'b',
]);

$test2 = function(callable $function): void { return; )
$test2(function (int $arg1) use ($test1) {
    return;
});

```

- 関数やメソッドを呼び出すとき、
  - 引数に直接リストを書く場合は中身を次の行に書き、1行につき1要素を書いていく
  - 引数に直接無名関数を書く場合は、処理の中身を次の行以降に書く

### 5. Control Structures

```php
<?php

if ($expr1) {
    // if body
} else if ($expr2) {
    // elseif body
} else {
    // else body
}

```

- **条件を表す括弧の中身が複数行になるような書き方はしない**

```php
<?php

switch ($expr) {
    case 0:
        echo 'First case';
        break;
    case 1:
        echo 'Second case';
        // no break
    case 2:
    case 3:
    case 4:
        echo 'Third case';
        return;
    default:
        echo 'Default case';
        break;
}

```

- 処理のあるケースに`break`などを入れない場合は、次の`case`との間に`// no break`を挟む
- **条件を表す括弧の中身が複数行になるような書き方はしない**

```php
<?php

while ($expr) {
    // structure body
}

```

- **`do while`は使用しない**
  - 有効に使える場面はあまりない
- **条件を表す括弧の中身が複数行になるような書き方はしない**

```php
<?php

for ($i = 0; $i < 10; $i++) {
    // for body
}

for (
    $i = 0;
    $i < 10;
    $i++
) {
    // for body
}

foreach ($iterable as $key => $value) {
    // foreach body
}

```

```php
<?php

try {
    // try body
} catch (FirstThrowableType $e) {
    // catch body
} catch (OtherThrowableType | AnotherThrowableType $e) {
    // catch body
} finally {
    // finally body
}

```

### 6. Operators

```php
<?php

// Unary operators
$i++;
++$i;
+$i;
-$i;
!$a;
~$a;
@$expr;
(int) $value;

// Binary operators
$a === $b;
$s1 . $s2;
$a ?? $b;

// Ternary operators
$foo ? $bar : $baz;

```

### 7. Closures

- **以下の3通りの書き方に限定する**
- 引数・返り値の型は**必ず設定する**

```php
<?php

$closure = function (int $arg1, string $arg2): bool {
    // body
};

$closure = function (int $arg1, string $arg2) use ($var1, $var2): bool {
    // body
};

$closure = function (
    int $arg1,
    string $arg2,
) use (
    $var1,
    $var2,
): bool {
    // body
};

```

### 8. Anonymous Classes

- 基本的な事項は4. Classes, Properties, and Methodsに従う
- クラスの内容を開始する括弧は
  - implementsまでを一行で書く場合は同じ行に書く
  - implementsを複数行で書く場合は次の行に書く

```php
<?php

// Brace on the same line
$instance = new class extends Foo implements HandleableInterface {
    // Class content
};

// Brace on the next line
$instance = new class extends Foo implements
    ArrayAccess,
    Countable,
    Serializable,
{
    // Class content
};

```

