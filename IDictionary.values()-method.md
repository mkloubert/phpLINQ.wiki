# IDictionary->values() method

Returns all values (s. [Values](https://msdn.microsoft.com/en-us/library/system.collections.idictionary.values%28v=vs.110%29.aspx)).

## Syntax

```php
public IEnumerable values();
```

## Result

The sequence with the values.

## Examples

```php
use \System\Collections;

$dict = new Dictionary();

$dict['TM'] = 5979;
$dict['MK'] = 23979;

foreach ($dict->values() as $val) {
    // [0] 5979
    // [1] 23979
}
```