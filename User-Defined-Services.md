Services in Tipsy are static objects. They are accessible in the same ways as [Built in Services](https://github.com/tipsyphp/tipsy/wiki/Built-in-Services). Services can be arrays, closures, classes or class instances. 


#### Array
```php
$tipsy->service('Service', [
	stuff => function() {
		// some stuff
	}
]);
```

#### Closure Function
Using a closure allows for the use of [Dependency Injection](https://github.com/tipsyphp/tipsy/wiki/Dependency-Injection) as you can see with this `$View` example.

```php
$tipsy->service('Service', function($View) {
	$service = [
		stuff => function() use ($View) {
			// some stuff
		}
	];
	return $service;
);
```

#### External Class
```php
class Service extends Tipsy\Service {
	public function stuff() {
		// stuff
	}
}
$tipsy->service('Service');
```

#### Class Instance
```php
class Service extends Tipsy\Service {
	public function stuff() {
		// stuff
	}
}
$tipsy->service('Service', new Service);
```


#### Anonymous Class
```php
$tipsy->service('Service', new class() extends Tipsy\Service {
	public function stuff() {
	}
});
```