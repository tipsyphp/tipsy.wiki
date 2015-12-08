The Tipsy app can be accessed either by it's static methods, object methods, or a combination of both.

### Object
```php
$t = new Tipsy\Tipsy;
$r->router()->home(function() {
    echo "it's good to be home";
});
$t->run();
```

---

### Static
```php
Tipsy\Tipsy::router()->home(function() {
    echo "it's good to be home";
});
Tipsy\Tipsy::run();
```

or

```php
use Tipsy\Tipsy;
Tipsy::router()->home(function() {
    echo "it's good to be home";
});
Tipsy::run();
```

---

### Combining both
You probably only need this if you are doing weird stuff.

```php
use Tipsy\Tipsy;
$tipsy = Tipsy::app();
$tipsy->router()->home(function() {
    echo "it's good to be home";
});
Tipsy::run();
```