# IDictionary->remove($item) method

Removes an item (s. [Remove()](https://msdn.microsoft.com/en-us/library/system.collections.ilist.remove%28v=vs.110%29.aspx)).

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
use \System\Collections;

$list = new Collection();

$list->add('TM');
$list->add('MK');

$a1 = $list->remove('MK');    // (true)
$a2 = $list->remove('MK');    // (false)
```