# IEnumerable->groupBy($keySelector [, $keyComparer]) method

Groups the elements of the sequence (s. [GroupBy()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.groupby%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable groupBy(callable $keySelector [, callable $keyComparer = null]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $keySelector  | callable  | The function that provides the key for an element.  |
| $keyComparer  | callable  | [OPTIONAL] The optional comparer for the keys. DEFAULT value is `NULL`.  |

## Result

Sequence of grouped elements.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromValues(true, 5979, '', 'TM', false, '23979', 'MK', null);

// [other]
//   - (true)
// [number]
//   - 5979
//   - '23979'
// [empty]
//   - ''
//   - (false)
//   - (null)
// [string]
//   - 'TM'
//   - 'MK'
$grps = $seq->groupBy(function($orgKey, $item) {
                          if (is_numeric($item)) {
                              return 'number';
                          }

                          if (empty($item)) {
                              return 'empty';
                          }

                          if (is_string($item)) {
                              return 'string';
                          }

                          return 'other';
                      });

// enumerate groups
foreach ($grps as $g) {
    // [0] 'other'
    // [1] 'number'
    // [2] 'empty'
    // [3] 'string'
    echo $g->key();

    // enumerate elements of current group
    foreach ($g as $item) {
        //TODO
    }
}
```