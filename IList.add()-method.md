# IDictionary->add($item) method

Adds a new item (s. [Add()](https://msdn.microsoft.com/en-us/library/system.collections.ilist.add%28v=vs.110%29.aspx)).

## Syntax

```php
public void add(mixed $item);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $item  | mixed  | The item to add.  |

## Examples

```php
use \System\Collections;

$list = new Collection();

$list->add('TM');
$list->add('MK');

$a1 = $list[0];    // 5979
$a2 = $list[1];    // 23979
```