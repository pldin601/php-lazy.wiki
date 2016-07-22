# php-lazy Generators

Set of lazy generators.

```php
range(int $from, int $to, int $step = 1): \Generator;

produce(callable $producer, mixed $initial = null): \Generator;

merge(\Iterator ...$generators): \Generator;

stream(resource $fh, int $buffer = STREAM_BUFFER_SIZE): \Generator;

lines(resource $fh): \Generator;
```
