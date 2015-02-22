# ISet->clear() method

Removes all items.

## Syntax

```php
public void clear();
```

## Examples

```php
use \System\Collections\Generic;

$set = new Set();

$set->add('TM');
$set->add('TM');

$a1 = count($set);    // 1

$set->clear();

$a2 = count($set);    // 0
```
