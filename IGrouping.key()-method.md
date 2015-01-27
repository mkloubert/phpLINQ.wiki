# IGrouping->key() method

Gets the key value of that group.

## Syntax

```php
public mixed key();
```

## Result

The key value.

## Examples

```php
use \System\Linq;

$seq = Enumerable::range(0, 10);

// group in 3 sections ('1' to '3')
$groups = $seq->groupBy(function($item) {
                            return strval(($item % 3) + 1);
                        });

foreach ($groups as $g) {
    // [0] '1'
    // [1] '2'
    // [2] '3'
    $key = $g->key();
}
```