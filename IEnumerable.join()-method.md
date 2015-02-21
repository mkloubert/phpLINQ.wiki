# IEnumerable->join($inner, $outerKeySelector, $innerKeySelector, $resultSelector [, $keyComparer]) method

Correlates the elements of that sequence and another based on matching keys (s. [Join()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.join%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable join(Traversable $inner,
                        callable $outerKeySelector,
                        callable $innerKeySelector,
                        callable $resultSelector
                        [, callable $keyComparer]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $inner  | Traversable\|array  | The other sequence.  |
| $outerKeySelector  | callable  | The key selector for the items of that sequence.  |
| $innerKeySelector  | callable  | The key selector for the items of the other sequence.  |
| $resultSelector  | callable  | The function that provides the result value for two matching elements.  |
| $keyComparer  | callable  | [OPTIONAL] The custom key comparer.  |

## Result

The new sequence.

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
              new Pet("Asta"     , $persons[1]));

$personSeq = Enumerable::fromArray($persons);
$petSeq    = Enumerable::fromArray($pets);

$joined = $personSeq->join($petSeq,
                           function($orgKey, $person) { return $person->Name; },
                           function($orgKey, $pet) { return $pet->Owner->Name; },
                           function($person, $pet) {
                               return sprintf('Owner: %s; Pet: %s',
                                              $person->Name,
                                              $pet->Name);
                           });

foreach ($joined as $item) {
    // [0] 'Owner: Tanja; Pet: WauWau'
    // [1] 'Owner: Marcel; Pet: Gina'
    // [2] 'Owner: Marcel; Pet: Schnuffi'
    // [3] 'Owner: Marcel; Pet: Asta'
    // [4] 'Owner: Yvonne; Pet: Schnuffel'
    // [5] 'Owner: Josefine; Pet: Lulu'
}
```