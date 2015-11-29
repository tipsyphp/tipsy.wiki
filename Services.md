Services in Tipsy are static models. They are accessible in the same ways as the built in services and models.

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