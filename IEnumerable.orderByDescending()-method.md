# IEnumerable->orderByDescending($sortSelector [, $algo]) method

Sorts the sequence in descending order (s. [OrderByDescending()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.orderbydescending%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable orderByDescending(callable $sortSelector [, callable $algo]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $sortSelector  | callable  | The callback that provides the sort value.  |
| $algo  | callable  | [OPTIONAL] The custom sort algorithm.  |

## Result

The ordered sequence.

## Examples

### Simple example

```php
$seq = Enumerable::fromValues(2, 3, 1);

// [3, 2, 1]
$a = $seq->orderByDescending(function($x) { return $x; })
         ->toArray();
```

### Custom algorithm

```php
$seq = Enumerable::fromValues('2', '3', '1');

// ['1', '2', '3']
$a = $seq->orderByDescending(function($x) { return $x; },
                             function($x, $y) { return strcmp($x, $y) * -1; })
         ->toArray();
```