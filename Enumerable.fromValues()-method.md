# Enumerable::fromValues($...) method

Creates a new instance from a list of values / objects of any size.

## Syntax

```php
public static Enumerable fromValues([mixed $val1 [, mixed $... ]]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $...  | mixed  | [OPTIONAL] The values / objects to add.  |

## Result

The new instance.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromValues(3,
                              'TM+MK',
                              null,
                              array('aX', 'bY'),
                              59.1979 + 239.1979,
                              new \stdClass(),
                              true);

$a1 = $seq[0];    // 3
$a2 = $seq[1];    // 'TM+MK'
$a3 = $seq[2];    // (null)
$a4 = $seq[3];    // array('aX', 'bY')
$a5 = $seq[4];    // 298.3958
$a6 = $seq[5];    // stdClass instance
$a7 = $seq[6];    // (true)
```
