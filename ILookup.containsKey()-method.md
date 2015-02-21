# ILookup->containsKey($key) method

Checks if a key exists (s. [Contains()](https://msdn.microsoft.com/en-us/library/bb548655%28v=vs.110%29.aspx)).

## Syntax

```php
public bool containsKey(mixed $key);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $key  | mixed  | The key.  |

## Result

`TRUE` if key was found; otherwise `FALSE`.

## Examples

```php
use \System\Linq;

class Person {
    public function __construct($name) {
        $this->Name = $name;
    }
	
    public $Name;
}

class Pet {
    public function __construct($name, Person $owner) {
        $this->Name = $name;
        $this->Owner = $owner;
    }
	
    public $Name;
    public $Owner;
}

$persons = array(new Person("Tanja"),
                 new Person("Marcel"),
                 new Person("Yvonne"),
                 new Person("Josefine"));

$pets = array(new Pet("Gina"     , $persons[1]),
              new Pet("Schnuffi" , $persons[1]),
              new Pet("Schnuffel", $persons[2]),
              new Pet("WauWau"   , $persons[0]),
              new Pet("Lulu"     , $persons[3]),
              new Pet("Sparky"   , $persons[0]),
              new Pet("Asta"     , $persons[1]));

$petSeq = Enumerable::fromArray($pets);

$lu = $petSeq->toLookup(function($orgKey, $pet) {
                            return $pet->Owner->Name;
                        });

// all are (true)
$e1 = isset($lu['Marcel']);
$e2 = $lu->offsetExists('Yvonne');
$e3 = $lu->containsKey('Tanja');
$e4 = isset($lu['Josefine']);

// (false)
$e5 = isset($lu['Julia']);
```