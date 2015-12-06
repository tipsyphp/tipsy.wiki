Middleware allows you to intercept or execute services before the app runs. Use the `run` function as you would construct. Middleware supports the same definitions as [Services](https://github.com/arzynik/tipsy/wiki/User-Defined-Services).

#### Login middleware example
```php
$tipsy = new Tipsy\Tipsy;

$tipsy->middleware('Tipsy\Service/LoginService', [
	run => function() {
		if (!$_SESSION['user']) {
			// login
		} else {
			$this->user = 'devin';
		}
	}
]);

$tipsy->router()->home(function($LoginService) {
	echo $LoginService->user;
});

$tipsy->run();
```



#### A middleware closure using dependency injection
```php
$tipsy->middleware(function($Request) {
	if ($Request->loc() == 'logout') {
		// do stuff
	}
});
```