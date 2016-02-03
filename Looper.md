Looper provides an interface similar to [Iterator](http://php.net/manual/en/class.iterator.php) with some [[Resource]] specific features.

---

### Methods

##### each
Looper allows the use of `$object->each()`, `foreach ($object)`, or `while($object->valid()` interchangeably.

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

##### filter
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


### Advanced Usage
You can see some more advanced examples in [tests/LooperTest.php](https://github.com/tipsyphp/tipsy/blob/master/tests/LooperTest.php).