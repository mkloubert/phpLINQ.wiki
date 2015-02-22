# ISet->remove($item) method

Removes an item.

## Syntax

```php
public bool remove(mixed $item);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $item  | mixed  | The item to remove.  |

## Result

Item was removed or not.

## Examples

```php
use \System\Collections\Generic;

$set = new Set();

$set->add('TM');
$set->add('MK');

$a1 = $set->remove('MK');    // (true)
$a2 = $set->remove('MK');    // (false)
```