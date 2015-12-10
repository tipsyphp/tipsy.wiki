Tipsy allows easy reference of a bunch of different services and models used within itself using [Dependency Injection](https://docs.angularjs.org/guide/di).

#### Services
For a list of all available services, see [Services](https://github.com/tipsyphp/Tipsy/wiki/Services).

```php
$tipsy->router()
	->when('user/:id', function($Params, $Scope, $View) {
		$Scope->user = $Params->id;
		$View->display('home');
  });
```

#### Class reference
```php
// Define the User
$tipsy->service('User', [
	sup => function() {
		return 'Sup '.$this->user;
	}
]);

// Set the route
$tipsy->router()
	->when('user', function($User) {
		echo $User->sup();
	});
```
