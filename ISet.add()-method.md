# ISet->add($item) method

Adds a new item.

## Syntax

```php
public bool add(mixed $item);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $item  | mixed  | The item to add.  |

## Result

Item was added or not.

## Examples

```php
use \System\Collections\Generic;

$set = new Set();

// (true)
$res1 = $set->add('TM');
// (false), because item is already in collection
$res2 = $set->add('TM');
```