# IList->clear() method

Removes all items (s. [Clear()](https://msdn.microsoft.com/en-us/library/system.collections.ilist.clear%28v=vs.110%29.aspx)).

## Syntax

```php
public void clear();
```

## Examples

```php
use \System\Collections;

$list = new Collection();

$list->add('TM');
$list->add('MK');

$a1 = count($list);    // 2

$list->clear();

$a2 = count($list);    // 0
```
