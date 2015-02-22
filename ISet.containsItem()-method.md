# ISet.containsItem($item) method

Checks if an item exists.

## Syntax

```php
public bool containsItem(mixed $item);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $item  | mixed  | The item to check.  |

## Result

`TRUE` if item was found; otherwise `FALSE`.

## Examples

```php
use \System\Collections\Generic;

$set = new Set();

$set->add('TM');

$a1 = $set->containsItem('TM');    // (true)
$a2 = $set->containsItem('MK');    // (false)
```