# IEnumerable->contains($value [, $comparer]) method

Determines whether the sequence contains a specified element (s. [Contains(TSource)](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.contains%28v=vs.100%29.aspx)).

## Syntax

```php
public bool contains(mixed $item [, callable $comparer]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $item  | mixed  | The element to search for.  |
| $comparer  | callable  | [OPTIONAL] The function that compares the current element with the value of `$item`. DEFAULT value is `NULL`.  |

## Result

`TRUE` if element was found; otherwise `FALSE`.

## Examples

### Simple example

```php
use \System\Linq;

$seq = Enumerable::fromValues(5979, 'TM', null);

// (true)
$a1 = $seq->contains("TM");

// (false)
$a2 = $seq->reset()
          ->contains(23979);
```

### Comparer

```php
use \System\Linq;

$seq = Enumerable::fromValues('tm', 'MK');

// (true)
$a = $seq->contains("TM", function($currentElement, $elementToSearchFor) {
                              return strtolower($currentElement) ==
                                     strtolower($elementToSearchFor);
                          });
```