# IDictionary->keys() method

Returns all keys (s. [Keys](https://msdn.microsoft.com/en-us/library/system.collections.idictionary.keys%28v=vs.110%29.aspx)).

## Syntax

```php
public IEnumerable keys();
```

## Result

The sequence with the keys.

## Examples

```php
use \System\Collections;

$dict = new Dictionary();

$dict['TM'] = '1979-09-05';
$dict['MK'] = '1979-09-23';

foreach ($dict->keys() as $key) {
    // [0] 'TM'
    // [1] 'MK'
}
```