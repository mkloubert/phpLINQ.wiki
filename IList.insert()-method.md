# IList->add($index, $item) method

Inserts an item (s. [Insert()](https://msdn.microsoft.com/en-us/library/system.collections.ilist.insert%28v=vs.110%29.aspx)).

## Syntax

```php
public void insert(int $index, mixed $item);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $index  | int  | The zero based index.  |
| $item  | mixed  | The item to add.  |

## Exceptions

| Type  | Description  |
| ------------- | ------------- |
| EnumerableException  | Index is out of range.  |

## Examples

```php
use \System\Collections;

$list = new Collection();

$list->add('TM');
$list->add('YS');
$list->insert(1, 'MK');

$a1 = $list[0];    // TM
$a2 = $list[1];    // MK
$a3 = $list[2];    // YS
```