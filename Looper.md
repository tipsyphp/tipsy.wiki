Looper provides an interface similar to [Iterator](http://php.net/manual/en/class.iterator.php) with some [[Resource]] specific features.

---

### Methods

##### each
Looper allows the use of `$loop->each()`, `foreach ($loop as $item)`, or `while($loop->valid()` interchangeably.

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
or
```php
while ($loop->valid()) {
	// $loop->current()
	$loop->next();
}
```

##### get
Get grabs an item in the loop by index.

```php
$loop->get(0);
```

##### json
Looper allows the use of `$loop->json()` or `json_encode($loop)` interchangeably.

```php
echo $loop->json();
```
or 
```php
echo json_encode($loop);
```

##### filter

##### not
Not works the same as filter except backwards

##### slice
Slice works similar to [array_slice](http://us3.php.net/manual/en/function.array-slice.php)

##### 
```php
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

---

### Advanced Usage
You can see some more advanced examples in [tests/LooperTest.php](https://github.com/tipsyphp/tipsy/blob/master/tests/LooperTest.php).