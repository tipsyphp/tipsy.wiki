Tipsy is an MVW (Model, View, Whatever) PHP framework inspired by [AngularJS](https://angularjs.org/). It provides a very lightweight, easy to use framework, capable of handling most server-side tasks.


## Getting Started

##### 1. Include Tipsy
See [Installation](https://github.com/arzynik/Tipsy/wiki/Installation) for more information. 

```php
composer require arzynik/tipsy
```

##### 2. Create a new instance of Tipsy

```php
use Tipsy\Tipsy;
$tipsy = new Tipsy;
```

##### 3. Add a route / page
Routes can be closures, classes, or class instances. Here we create a route using a closure, and assign the internal **$Scope** and **$View** properties.

```php
$tipsy->router()
	->when('/', function($Scope, $View) {
		$Scope->user = 'Devin';
		$View->display('home');
	});
```

##### 4. Create a View
All views are [PHTML View Templates](https://github.com/arzynik/tipsy/wiki/PHTML-View-Templates). Create a file called **home.phtml**

```phtml
<div class="content">
	<h1>Welcome <?=$user?>!</h1>
</div>
```

##### 5. Start Tipsy
Once you have defined your stuff you can start the process like below.

```php
$tipsy->run();
```

---

For more detailed examples see [Examples](https://github.com/arzynik/tipsy/wiki/Examples).