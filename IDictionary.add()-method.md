# IDictionary->add($key, $value) method

Adds a new entry (s. [Add()](https://msdn.microsoft.com/en-us/library/system.collections.idictionary.add%28v=vs.110%29.aspx)).

## Syntax

```php
public function add($key, $value);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $key  | mixed  | The key.  |
| $value  | mixed  | The value.  |

## Result

The dictionary instance itself.

## Exceptions

| Type  | Description  |
| ------------- | ------------- |
| EnumerableException  | There is already an entry with that key.  |

## Examples

```php
use \System\Collections;

$dict = new Dictionary();

$dict->add('TM', 5979);
$dict->add('MK', 23979);

$a1 = $dict['TM'];    // 5979
$a2 = $dict['MK'];    // 23979
```