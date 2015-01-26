# Enumerable::fromArray($arr) method

Creates a new instance from an array.

## Syntax

```php
public static Enumerable fromArray(array $arr);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $arr  | array  | The array with the items.  |

## Result

The new instance.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromArray(array(2,
                                   'MK',
                                   false,
                                   array('X', 'Y', 'Z'),
                                   239.1979,
                                   null,
                                   new \stdClass()));

$a1 = $seq[0];    // 2
$a2 = $seq[1];    // 'MK'
$a3 = $seq[2];    // (false)
$a4 = $seq[3];    // array('X', 'Y', 'Z')
$a5 = $seq[4];    // 239.1979
$a6 = $seq[5];    // (null)
$a7 = $seq[6];    // stdClass instance
```