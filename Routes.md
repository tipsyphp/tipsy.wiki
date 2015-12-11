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
Routes accept params similar to [Express Routes](http://expressjs.com/en/4x/api.html#req).

```php
$tipsy->router()->when('user/:name', function($Params) {
    echo $Params->name;
});
```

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

#### Routing URLs
Tipsy will either read your `$_SERVER['REQUEST_URI']`, or a `$_REQUEST['__url']` variable. 

For more information on how to set up routing, see [Server Config](https://github.com/tipsyphp/tipsy/wiki/Server-Config)
