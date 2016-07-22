# php-lazy Generators

Set of lazy generators.

## range
Returns generator with range of elements.

```php
$generator = range($from, $to, $step);
```

### Params:
* **int** *$start* First value of the sequence.
* **int** *$end* The sequence is ended upon reaching end value.
* **int** *$step* If a step value is given, it will be used as the increment between elements in the sequence. Step should be given as a positive number. If not specified, step will default to 1.

### Return:
* **\Generator** Created generator.
