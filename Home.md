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
