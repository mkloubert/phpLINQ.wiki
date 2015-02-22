# IList::addItems($...) method

Adds a list of items.

## Syntax

```php
public void addItems([mixed $val1 [, mixed $... ]]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $...  | mixed  | [OPTIONAL] The values / objects to add.  |

## Examples

```php
use \System\Collections;

$list = new Collection();

$list->addItems(3,
                'TM+MK',
                null,
                array('aX', 'bY'),
                59.1979 + 239.1979,
                new \stdClass(),
                true);

$a1 = $list[0];    // 3
$a2 = $list[1];    // 'TM+MK'
$a3 = $list[2];    // (null)
$a4 = $list[3];    // array('aX', 'bY')
$a5 = $list[4];    // 298.3958
$a6 = $list[5];    // stdClass instance
$a7 = $list[6];    // (true)
```
