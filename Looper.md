Looper provides an interface similar to [Iterator](http://php.net/manual/en/class.iterator.php) with some [[Resource]] specific features.

---

### Methods

#### each
Looper allows the use of either `$object->each()` or `foreach ($object)` interchangeably.

```php
foreach ($loop as $item) {
	//item
}
```
or
```php
$loop->each(function() {
	// $this
});
```

#### filter

$loop = new \Tipsy\Looper([
	(object)['a' => 1],
	(object)['a' => 2],
	(object)['a' => 3]
]);
$val = 0;
$loop->each(function() use (&$val) {
	$val += $this->a;
});
echo $val; // outputs 6
```