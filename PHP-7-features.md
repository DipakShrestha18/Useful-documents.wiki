## Scalar Type Declarations and Return Type Declarations
* There are three techniques you can do Type Declarations - none, coercive, strict 
* Types that can be used – array, bool, float, int, string 
* 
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
