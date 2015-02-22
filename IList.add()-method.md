# IList->add($item) method

Adds a new item (s. [Add()](https://msdn.microsoft.com/en-us/library/system.collections.ilist.add%28v=vs.110%29.aspx)).

## Syntax

```php
public int add(mixed $item);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $item  | mixed  | The item to add.  |

## Result

The zero based index of the inserted item.

## Examples

```php
use \System\Collections;

$list = new Collection();

// 0
$i1 = $list->add('TM');
// 1
$i2 = $list->add('MK');

$a1 = $list[0];    // TM
$a2 = $list[1];    // MK
```