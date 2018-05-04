# IEnumerable->order([$algo]) method

Sorts the sequence in ascending order by using the elements as sort values.

## Syntax

```php
public IEnumerable order([callable $algo]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $algo  | callable  | [OPTIONAL] The custom sort algorithm.  |

## Result

The ordered sequence.

## Examples

### Simple example

```php
$seq = Enumerable::values(2, 3, 1);

// [1, 2, 3]
$a = $seq->order()
         ->toArray();
```

### Custom algorithm

```php
$seq = Enumerable::values('2', '3', '1');

// ['3', '2', '1']
$a = $seq->order(function($x, $y) { return strcmp($x, $y) * -1; })
         ->toArray();
```