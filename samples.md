If you have not done so already, please have a look at the [basics](../basics) page.

## Enumerable code samples

All code samples below will use the same Enumerable class

```php
use Lasso3000\Enumerable;

class MyEnumerable
    use Enumerable;

    protected function __each()
    {
        yield 'FIRST';
        yield 'SECOND';
        yield 'THIRD';
    }

    // ...rest of class definition goes here
end
```

### Example 1: Use _each_ to run a callback against every element

```php
$myEnum = new MyEnumerable();

// You can use a built-in function
$myEnum->each('var_dump')

// Prints string(5) "FIRST" string(6)\n"SECOND" string(5)\n"THIRD"\n on the console

// or define your own using a closure
$myEnum->each(
    function($elem)
    {
        echo strrev($elem);
    }
)

// Prints TSRIFDNOCESDRIHT on the the console
```