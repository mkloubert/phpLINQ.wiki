# IDictionary->remove($key) method

Removes an entry by key (s. [Remove](https://msdn.microsoft.com/en-us/library/system.collections.idictionary.remove%28v=vs.110%29.aspx)).

## Syntax

```php
public bool remove(mixed $key);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $key  | mixed  | The key to remove.  |

## Result

`TRUE` if key / entry has been removed; otherwise `FALSE`.

## Examples

```php
use \System\Collections;

$dict = new Dictionary();

$dict['TM'] = '1979-09-05';
$dict['MK'] = '1979-09-23';

$a1 = $dict->remove('MK');    // (true)
$a2 = $dict->remove('MK');    // (false)
```