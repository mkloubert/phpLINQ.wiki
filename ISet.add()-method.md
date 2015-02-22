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
$res1 = $list->set('TM');
// (false), because item is already in list
$res2 = $list->set('TM');
```