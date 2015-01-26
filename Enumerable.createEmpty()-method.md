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
use \System\Collections;

$dict = Dictionary::createEmpty();

// 0
$a = count($dict);
```
