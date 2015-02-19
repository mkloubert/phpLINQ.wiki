# IEnumerable->singleOrDefault([$predicateOrDefaultValue [, $defValue]]) method

Returns the one and only element of the sequence, or a default value if no element was found (s. [SingleOrDefault()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.singleordefault%28v=vs.100%29.aspx)).

An exception is thrown, if more than one element was found.

## Syntax

```php
public mixed singleOrDefault([mixed $predicateOrDefaultValue [, mixed $defValue]]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicateOrDefaultValue  | callable\|mixed  | [OPTIONAL] If only one argument is passed and that value is NOT callable, it is used as default value; otherwise it is used as condition to find the value. DEFAULT value is `NULL`  |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty. DEFAULT value is `NULL`.  |

## Result

The one and only value of the sequence or the default value.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues();
$seq2 = Enumerable::fromValues(5979);
$seq3 = Enumerable::fromValues(5979, 23979);
$seq4 = Enumerable::fromValues(11, 22);
$seq5 = Enumerable::fromValues(1, 2);
$seq6 = Enumerable::fromValues(111, 222, 333, 444);

// 'TM'
$a1 = $seq1->singleOrDefault('TM');
// 5979
$a2 = $seq2->singleOrDefault('TM');
// THROWS EXCEPTION
$a3 = $seq3->singleOrDefault('TM');
// 22
$a4 = $seq4->singleOrDefault(function($i) {
                                 return $i > 20;
                             }, 'TM');
// 'MK'
$a5 = $seq5->singleOrDefault(function($i) {
                                 return $i > 2;
                             }, 'MK');
// THROWS EXCEPTION
$a6 = $seq6->singleOrDefault(function($i) {
                                 return $i > 100 && $i < 400;
                             }, 'MK');
```