## Scalar Type Declarations and Return Type Declarations
* There are three techniques you can do Type Declarations - no declaration, coercive, strict
  * no declaration - return value as it is
  * coercive declaration - coerces value before returning it
  * strict declaration - raises an error if the type does not match
* Types that can be used – array, bool, float, int, string 

```
Scalar Type
5.6
function sum($a, $b) {
}

7
declare(strict_types=1); - Use only for strict techniques
function sum(int $a, int $b) {
}
```

```
Return Type
Takes a return value and convert it into int
5.6
function sum($a, $b)  {
}

7
declare(strict_types=1); - Use only for strict techniques
function sum(int $a, int $b): int {
}
```

## Combine comparison operator (Spaceship operator) - <=>
`$a  <=> $b`
* Returns -1 when $a side is less than $b
* Returns 0 when both sides are equal
* Returns 1 when $b is less than $a

## Null coalescing operator - ??
* Returns the first value that exists and is not NULL

```
$value = $user_value ?? $default_value;

5.6
if (isset($user_value)) {
  $value = $user_value;
} else {
  $value = $default_value;
}

$value = $a ?? $b ?? $c ?? $d ?? $e ?? $default_value;
```
## Anonymous classes
* Useful for 'throw-away' class
```
$quick_deck = new class(52) {
  private $card_count;

  public function __constructor(int $num) {
    $this->card_count = $num
  }
}
```
## Arrays as constants
* const is defined at compile time where as define get defines at runtime
* Cannot use const is conditional statement (for eg if this is sometime at runtime do 
this else do something else)
```
PHP 5.6
const APP_DIRS = array('app', 'incl', 'lib');

PHP 7
define ('APP_DIRS', array('app', 'incl', 'lib'));
This is a little bit slower but we can put this at runtime instead of compile time. 
We have the ability to put this inside if statement saying if this is something at
runtime then do this.
```
## Uniform variable syntax
```
$name = 'car';
$car = array('name' => 'Jetta', 'year' => 2019);
echo $$name['name'];

// PHP 5: Warning: Illegal offset string 'name'
// Evaluated as ${$name['name']}

// PHP 7: Jetta
// Evaluated as ($$name)['name']
```