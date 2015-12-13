#### Basic usage

```php
use Tipsy\Tipsy;

$app = new Tipsy;
$app->get('home', function($View) {
	$View->display('home', [user => 'crystal']);
});
```

```phtml
<h1>Hello <?=$user?></h1>
```


#### API & DBO usage

```php
$app->post('drink/:id', function($Params, $Request, $Maitai) {
    $Maitai
        ->load($Params->id)
        ->serialize($Request->request())
        ->save();
        echo $Maitai->json()
    });
```

###### POST /drink/1?rating=5&name=maitai
```
{"id": 1, "name": "maitai", "rating": 5}
```

---

#### Example code

All example code is provided in their own repo with 1 click deployments provided free by [Heroku](http://heroku.com).


- [tipsyphp/tipsy-hello-world](https://github.com/tipsyphp/tipsy-hello-world) - A very simple Tipsy example using Apache.
- [tipsyphp/tipsy-example-blog](https://github.com/tipsyphp/tipsy-example-blog) - An example blog using view templates, MySQL and Nginx/Apache. 
- [tipsyphp/tipsy-example-mvc](https://github.com/tipsyphp/tipsy-example-mvc) - An MVC (Model View Controller) structured example using Apache and phtml
- [arzynik/beersquirrel](https://github.com/arzynik/beersquirrel) - An direct from clipboard image & text sharing tool using MySQL/PostgreSQL, Nginx, and AngularJS.
- [arzynik/beerplease](https://github.com/arzynik/beerplease), [arzynik/beerplease/tree/icecream](https://github.com/arzynik/beerplease/tree/icecream) - A customizable single page payment system using Stripe API on Nginx or Apache.
- [arzynik/pulpoloco](https://github.com/arzynik/pulpoloco) - A permalink capable MySQL/PostgreSQL URL shortener utilizing Tipsy's Static shorthand methods and AngularJS.