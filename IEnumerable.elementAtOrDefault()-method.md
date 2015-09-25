# IEnumerable->elementAtOrDefault($index [, $defValue]) method

Returns a value at a specific position or a default value if not found (s. [ElementAtOrDefault()](https://msdn.microsoft.com/en-us/library/vstudio/bb494386%28v=vs.100%29.aspx)).

## Syntax

```php
public function elementAtOrDefault(int $index
                                   [, mixed $defValue = null ]) : mixed;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $index  | [int](http://php.net/manual/en/language.types.integer.php)  | The zero-based index.  |
| $defValue  | mixed  | [OPTIONAL] The value to return if element was not found.  |

### $index

The zero based index.

### $defValue

Is returned if element was not found.

## Result

The value / default value.

## Examples

### In range

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, 2, 3);

// 2
$res = $seq->elementAtOrDefault(1, 'TM');
```

### Empty

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues();

// 'TM'
$res = $seq->elementAtOrDefault(1, 'TM');
```

### Out of range

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, 2, 3);

// (false)
$res = $seq->elementAtOrDefault(3, false);
```
