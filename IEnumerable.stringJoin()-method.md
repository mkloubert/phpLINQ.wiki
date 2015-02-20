# IEnumerable->stringJoin($separator, [$selector]) method

Joins the elements of that sequence to one string.

## Syntax

```php
public string stringJoin(string $separator [, callable $selector]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $separator  | string  | The string expression that separates two elements.  |
| $selector  | callable  | [OPTIONAL] The custom string provider for an element.  |

## Result

The generated string.

## Examples

```php
$seq = Enumerable::values('TM', 'MK');

// 'TM+MK'
$a1 = $seq->stringJoin('+');

// 'tm+mk'
$a2 = $seq->reset()
          ->stringConcat('+',
                         function($x) {
                             return strtolower($x);
                         });
```
