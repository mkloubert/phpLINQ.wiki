# Enumerable::createEmpty() method

Creates a new empty instance.

## Syntax

```php
public static function createEmpty();
```

## Result

The new instance.

## Examples

```php
use \System\Linq;

$dict = Enumerable::createEmpty();

// 0
$a = count($dict);
```
