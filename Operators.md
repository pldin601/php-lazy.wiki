## map(callable $func, Iterator $source)
Applies the function to the elements of the given iterator.

### Example:
```php
$generator = range(0, 9); // 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
$function = function ($a) {
    return $a + $a;
};
$newGenerator = map($function, $generator); // 0, 2, 4, 6, 8, 10, 12, 14, 16, 18
```

### Params:
* **callable** *$func* Function to be used to transform generating items.
* **Iterator** *$source* Iterator to run through the function.

### Return:
* **Generator**


## filter(callable $func, Iterator $source)
Filters elements of an iterator using a callback function.

### Example:
```php
$generator = range(0, 9); // 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
$function = function ($a) {
    return $a % 2 == 0;
};
$newGenerator = filter($function, $generator); // 0, 2, 4, 6, 8
```

### Params:
* **callable** *$func* The callback function to use.
* **Iterator** *$source* The source to iterate over.

### Return:
* **Generator**


## reject(callable $func, Iterator $source)
Rejects elements of an iterator using a callback function.

### Example:
```php
$generator = range(0, 9); // 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
$function = function ($a) {
    return $a % 2 == 0;
};
$newGenerator = reject($function, $generator); // 1, 3, 5, 7, 9
```

### Params:
* **callable** *$func* The callback function to use.
* **Iterator** *$source* The source to iterate over.

### Return:
* **Generator**


## take(int $amount, Iterator $source)
Takes a few first generated items.

### Example:
```php
$generator = range(0, 9); // 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
$newGenerator = take(5, $generator); // 0, 1, 2, 3, 4
```

### Params:
* **int** *$amount* How many items must be taken.
* **Iterator** *$source* The source to take from.

### Return:
* **Generator**


## skip(int $amount, Iterator $source)
Skips a few first generated items.

### Example:
```php
$generator = range(0, 9); // 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
$newGenerator = skip(5, $generator); // 5, 6, 7, 8, 9
```

### Params:
* **int** *$amount* How many items must be skipped.
* **Iterator** *$source* The source to iterate over.

### Return:
* **Generator**

## tail(Iterator $source)
Skips first generated item.

### Example:
```php
$generator = range(0, 9); // 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
$newGenerator = tail($generator); // 1, 2, 3, 4, 5, 6, 7, 8, 9
```

### Params:
* **Iterator** *$source* The source to iterate over.

### Return:
* **Generator**


## zipWith(callable $with, Iterator $source1, Iterator $source2)
Calls the given function $with pairwise on each member of both iterators and returns generator of call results. If one of iterators contains more elements than other, null will be used as lacking element.

### Example:
```php
$g1 = range(0, 4); // 0, 1, 2, 3, 4
$g2 = range(5, 9); // 5, 6, 7, 8, 9
$zipper = function ($a, $b) {
    return [$a, $b];
};
$generator = zipWith($zipper, $g1, $g2); // [0, 5], [1, 6], [2, 7], [3, 8], [4, 9]
```

### Params:
* **callable** *$with* Function used to merge zipping items.
* **Iterator** $source1 First source.
* **Iterator** $source2 Second source.

### Return:
* **Generator**

