Middleware allows you to intercept or execute services before the app runs. Use the `run` function as you would construct.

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