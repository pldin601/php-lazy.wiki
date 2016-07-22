### Namespace
`RG\Lazy\Generators`

## range(int $from, int $to, int $step)
Creates generator with range of elements.

### Example:
```php
$generator = range($from, $to, $step);
```

### Params:
* **int** *$start* First value of the sequence.
* **int** *$end* The sequence is ended upon reaching end value.
* **int** *$step* If a step value is given, it will be used as the increment between elements in the sequence. Step should be given as a positive number. If not specified, step will default to 1.

### Return:
* **Generator** Created generator.


## produce(callable $producer, mixed $initial = null)
Returns generator that calls $producer as long as it returns non-null value. It can be used as infinity generator. As argument `$producer` receives result of previous `$producer` call. If `$producer` called first time it receives `$initial` as argument.

### Example:
```php
$producer = function ($param) {
    return $param + $param;
};

$generator = produce($producer, 1);
```

### Params:
* **callable** *$producer* Function that used to produce items.
* **mixed** *$initial* Optional value that will be used as the argument when producing first item.

### Return:
* **Generator** Created generator.


## merge(Iterator[] ...$iterators)
Merges multiple iterators into one generator.

### Example:
```php
$generator = merge($iterator1, $iterator2);
```

### Params:
* **Iterator[]** *...$iterators* List of iterators that will be merged into single generator.

### Return:
* **Generator** Created generator.

## stream(resource $fh, int $buffer = STREAM_BUFFER_SIZE)
Creates generator that reads raw data from stream.

### Example:
```php
$fh = fopen('http://example.com/infinity-stream.flv', 'r');

$generator = stream($fh);
consume($consumer, $generator);

fclose($fh);
```

### Params:
* **resource** *$fh* File handle to read data from.
* **int** *$buffer* Buffer size which will be used when reading data.

### Return:
* **Generator** Created generator.


## lines(resource $fh)
Creates generator that reads stream line by line.

```php
$fh = fopen('sometext.txt');

$generator = lines($fh);

foreach ($generator as $line) {
    echo $line . PHP_EOL;
}

fclose($fh);
```

### Params:
* **resource** *$fh* File handle to read data from.

### Return:
* **Generator** Created generator.