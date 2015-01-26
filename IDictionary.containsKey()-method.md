# IDictionary->containsKey($key) method

Checks if a key exists (s. [Clear()](https://msdn.microsoft.com/en-us/library/system.collections.idictionary.clear%28v=vs.110%29.aspx)).

## Syntax

```php
public function containsKey(mixed $key);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $key  | mixed  | The key.  |

## Result

`TRUE` if key was found; otherwise `FALSE`.

## Examples

```php
use \System\Collections;

$dict = new Dictionary();

$dict['TM'] = '1979-09-05 23:09';

$a1 = $dict->containsKey('TM');    // (true)
$a2 = $dict->containsKey('MK');    // (false)
```