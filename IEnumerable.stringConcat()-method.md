# IEnumerable->stringConcat([$selector]) method

Concats the elements of that sequence to one string.

## Syntax

```php
public string stringConcat([callable $selector]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $selector  | callable  | [OPTIONAL] The custom string provider for an element.  |

## Result

The generated string.

## Examples

```php
$seq = Enumerable::values('TM', 'MK');

// 'TMMK'
$a1 = $seq->stringConcat();

// 'tmmk'
$a2 = $seq->reset()
          ->stringConcat(function($x) {
                             return strtolower($x);
                         });
```
