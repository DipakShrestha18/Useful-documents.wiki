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
