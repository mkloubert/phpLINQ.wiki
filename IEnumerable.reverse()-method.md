# IEnumerable->reverse() method

Reverses the order of the sequence (s. [Reverse()](https://msdn.microsoft.com/en-us/library/vstudio/bb358497%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable reverse();
```

## Result

The new sequence.

## Examples

```php
$seq = Enumerable::values(2, 3, 1);

// [1, 3, 2]
$a = $seq->reverse()
         ->toArray();
```
