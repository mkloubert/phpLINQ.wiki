# IEnumerable->ofType($type) method

Filters all elements of the sequence with a specific type (s. [OfType()](https://msdn.microsoft.com/en-us/library/vstudio/bb360913%28v=vs.100%29.aspx)).

## Syntax

```php
public function ofType(string|ReflectionClass $type) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $type  | [string](http://php.net/manual/en/language.types.string.php)\|[ReflectionClass](http://php.net/manual/en/class.reflectionclass.php)  | The type / class.  |

### $type

The type / class.

If an item is an object, the following values are valid:

* The full class / interface name
* The underlying [ReflectionClass](http://php.net/manual/en/class.reflectionclass.php) object
* `callable` (for [PHP callables](http://php.net/manual/en/language.types.callable.php) like [closures](http://php.net/manual/en/class.closure.php), [functions](http://php.net/manual/en/language.functions.php) or objects with magic [__invoke()](http://php.net/manual/en/language.oop5.magic.php#object.invoke)) method
* `object`

If an item is a `NULL` reference, the following values are valid:

* `null`
* empty string

For all other items:

* strings that are returned by [gettype()](http://php.net/manual/en/function.gettype.php)
* `bool` (s. [is_bool()](http://php.net/manual/en/function.is-bool.php))
* `callable` (s. [is_callable()](http://php.net/manual/en/function.is-callable.php))
* `int` (s. [is_int()](http://php.net/manual/en/function.is-int.php))
* `numeric` (s. [is_numeric()](http://php.net/manual/en/function.is-numeric.php))
* `null`
* `scalar` (s. [is_scalar()](http://php.net/manual/en/function.is-scalar.php))

## Result

The new filtered [[sequence|System.Collections.IEnumerable interface]].

## Examples

### Booleans

```php
use \System\Linq;

$seq = Enumerable::fromValues(1, null, false, '2', true, 0, 3);

foreach ($seq->ofType('bool') as $item) {
    // [0] (false)
    // [1] (true)
}
```

### Callables

```php
use \System\Linq;

class CallableClass {
    public function __invoke() {
    }
}

$seq = Enumerable::fromValues(1,
                              null,
                              new CallableClass(),
                              '\trim',
                              '',
                              false,
                              '2',
                              function() { },
                              true,
                              0.0,
                              3);

foreach ($seq->ofType('callable') as $item) {
    // [0] \CallableClass
    // [1] '\trim'
    // [2] \Closure
}
```

### Integers

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, null, false, '2', true, 0.0, 3);

foreach ($seq->ofType('int') as $item) {
    // [0] 1
    // [1] 3
}
```

### (null) references

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, null, 'null', false, '2', true, 0.0, 3);

// 1
$cnt = count($seq->ofType('null'));
```

### Numeric

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1,
                              null,
                              new stdClass(),
                              '2',
                              3.5,
                              false,
                              true,
                              new DateTime());

foreach ($seq->ofType('numeric') as $item) {
    // [0] 1
    // [1] '2'
    // [2] 3.5
}
```

### Objects (general)

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1,
                              null,
                              new stdClass(),
                              '2',
                              3.0,
                              false,
                              true,
                              new DateTime());

foreach ($seq->ofType('object') as $item) {
    // [0] \stdClass
    // [1] \DateTime
}
```

### Objects (specific)

```php
use \System\Linq\Enumerable;
$seq = Enumerable::fromValues(1,
                              null,
                              new stdClass(),
                              '2',
                              3.0,
                              false,
                              true,
                              new DateTime());

foreach ($seq->ofType(DateTime::class) as $item) {
    // [0] \DateTime
}
```

### Objects (specific by reflector)

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1,
                              null,
                              new stdClass(),
                              '2',
                              3.0,
                              false,
                              true,
                              new DateTime());

$rc = new ReflectionClass(stdClass::class);

foreach ($seq->ofType($rc) as $item) {
    // [0] \stdClass
}
```

### Scalars

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1,
                              null,
                              new stdClass(),
                              '2',
                              3.0,
                              false,
                              true,
                              new DateTime());

foreach ($seq->ofType('scalar') as $item) {
    // [0] 1
    // [1] '2'
    // [2] 3.0
    // [3] (false)
    // [4] (true)
}
```

### Strings

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, null, '2', 3);

foreach ($seq->ofType('string') as $item) {
    // [0] '2'
}
```