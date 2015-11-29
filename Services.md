Services in Tipsy are static objects. They are accessible in the same ways as [Built in Services](https://github.com/arzynik/tipsy/wiki/Built-in-Services).

```php
$tipsy->service('Service', [
	hello => function() {
		return 'world';
	}
]);
$tipsy->router()
	->home(function($Service) {
		echo $Service->hello();
	});
```