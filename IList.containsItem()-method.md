# IList.containsItem($item) method

Checks if an item exists (s. [Contains()](https://msdn.microsoft.com/en-us/library/system.collections.ilist.contains%28v=vs.110%29.aspx)).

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
use \System\Collections;

$list = new Collection();

$list->addItems('TM', 'MK');

$a1 = $list->containsItem('TM');    // (true)
$a2 = $list->containsItem('MK');    // (true)
$a3 = $list->containsItem('YS');    // (false)
```