# Dictionary::fromValues($...) method

Creates a new instance from a list of values / objects of any size.

## Syntax

```php
public static Dictionary fromValues([mixed $val1 [, mixed $... ]]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $...  | mixed  | [OPTIONAL] The values / objects to add.  |

## Result

The new instance.

## Examples

```php
use \System\Collections;

$dict = Dictionary::fromValues(1,
                               'TM',
                               null,
                               array('a', 'b'),
                               59.1979,
                               true,
                               new \stdClass());

$a1 = $dict[0];    // 1
$a2 = $dict[1];    // 'TM'
$a3 = $dict[2];    // (null)
$a4 = $dict[3];    // array('a', 'b')
$a5 = $dict[4];    // 59.1979
$a6 = $dict[5];    // (true)
$a7 = $dict[6];    // stdClass instance
```
