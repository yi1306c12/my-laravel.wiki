# ファイル拡張子

- YAML: `.yml`で統一
  - laravelに合わせる

# 差分管理を見やすくする

- `,`で区切る記述を複数行に分けるときは、最終行にも`,`をつける
  - `,`の有無も変更に入るので、ただ最終行になったor最終行でなくなっただけでもハイライトされる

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
}
```
