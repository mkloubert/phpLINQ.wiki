# IDictionary->clear() method

Removes all entries (s. [Clear()](https://msdn.microsoft.com/en-us/library/system.collections.idictionary.clear%28v=vs.110%29.aspx)).

## Syntax

```php
public function clear();
```

## Result

The dictionary instance itself.

## Examples

```php
use \System\Collections;

$dict = new Dictionary();

$dict->add('TM', 5979);
$dict->add('MK', 23979);

$a1 = count($dict);    // 2

$dict->clear();

$a2 = count($dict);    // 0
```
