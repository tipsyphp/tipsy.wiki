#### Methods
The router supports any amount of routes, methods, and can be chained.

```php
$tipsy->router()->get('hello', function() {
	echo 'World';
});
```

See [Route Methods](https://github.com/tipsyphp/tipsy/wiki/Route-Methods) for more information. For more control on routes see [Advanced Routing](https://github.com/tipsyphp/tipsy/wiki/Advanced-Routing).

---

#### Controllers
A route controller can be a closure function, class name, tipsy controller, class instance, or anonymous class.

```php
$tipsy->router()->when('some/page', new class() extends Tipsy\Controller {
	public function init() {
		echo 'Page';
	}
});
```

See [Controller Types](https://github.com/tipsyphp/tipsy/wiki/Route-Controller-Types) for more information.

---

#### Route Params
Routes accept colon delimited params, as well as regex routes.

```php
$tipsy->router()->when('user/:name', function($Params) {
	echo $Params->name;
});
```

See [Route Params](https://github.com/tipsyphp/tipsy/wiki/Route-Params-%26-Regex) for more information.

---

#### Method Chaining
The router methods return the router object to allow chaining.

```php
$tipsy->router()
	->home(function() {
		echo 'Sup home boy';
	})
	->when('cats', function() {
		echo 'Every kind of cat.';
	})
	->otherwise(function() {
		echo '404';
	});
```

---

#### Dependency Injection
All controllers support Dependency Injection of both [User Defined Services](https://github.com/tipsyphp/tipsy/wiki/User-Defined-Services) and [Built in Services](https://github.com/tipsyphp/tipsy/wiki/Built-in-Services).

```php
$tipsy->router()
	->when('user/:id', function($Params, $View) {
		$View->display('home', ['user' => $Params->id]);
	});
```

See [Dependency Injection](https://github.com/tipsyphp/tipsy/wiki/Dependency-Injection) for more information.

---

#### Route Aliases
Routes can be mapped from one route to another.

```php
$tipsy->router()
	->when('item/edit/:id', function($Params) {
		echo $Params->id;
	})
	->alias('item/:id/edit', 'item/edit/:id');
```

See [Route Aliases](https://github.com/tipsyphp/tipsy/wiki/Route-Aliases) for more information.

---

#### Routing URLs
Tipsy will either read your `$_SERVER['REQUEST_URI']`, or a `$_REQUEST['__url']` variable. 

For more information on how to set up routing, see [Server Config](https://github.com/tipsyphp/tipsy/wiki/Server-Config)
