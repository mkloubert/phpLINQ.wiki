# IList.indexOf($item) method

Returns the zero based index of the first occurence of an tem (s. [IndexOf()](https://msdn.microsoft.com/en-us/library/system.collections.ilist.indexof%28v=vs.110%29.aspx)).

## Syntax

```php
public int indexOf(mixed $item);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $item  | mixed  | The item to search.  |

## Result

The zero based index or `-1` if not found.

## Examples

```php
use \System\Collections;

$list = new Collection();

$list->addItems('TM', 'MK');

$a1 = $list->indexOf('TM');    // 0
$a2 = $list->indexOf('MK');    // 1
$a3 = $list->indexOf('YS');    // -1
```