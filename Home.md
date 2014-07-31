Tipsy is an MVW (Model, View, Whatever) PHP framework inspired by [AngularJS](https://angularjs.org/).


---

#### Create a new instance of Tipsy

```php
$t = new Tipsy;
```

#### Add a route / page
Routes can be closures, classes, or class instances. Here we create a route using a closure, and assign the internal **$Scope** and **$View** properties.

```php
$t->router()
	->when('/', function($Scope, $View) {
		$Scope->user = 'Devin';
		$View->display('home');
	});
```

#### Templates
All templates are **PHTML**. An example home.phtml

```phtml
<div class="content">
	<h1>Welcome <?=$user?>!</h1>
</div>
```




#### Start Tipsy
Once you have defined your models and routes you can start the process like below.

```php
$t->start();
```


## Other stuff

#### PHP Short Tags
If you are using templates, I highly recommend enabling PHP short tags. It will save you lots of time when working with variables.

```php
<?php echo $something ?>			// A normal opening tags, output, and closing
<?=$something?>						// A short tag, out, and closing
```

To enable short tags, add the following line to your **php.ini**
```ini
short_open_tag = On
```

Or you can add it using an Apache **.htaccess**
```
php_value short_open_tag On
```