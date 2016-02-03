Tipsy provides a simple ORM for SQL.

---

### Methods

##### load
Load is called on class instantiation, or when called using object notation. Accepts either an **id**, an array, or ab object to construct.

**Load the object by $id from the database**
```php
$User->load($id);
```
or
```php
User::o($id);
```

**Create a new object with an array.**  You may also pass an object instead of an array in replace of any of the 3 examples below.
```php
$user = $User->load([
	name => 'devin'
]);
```
or
```php
$user = new User([
	name => 'devin'
]);
```
or
```php
$user = User::o([
	name => 'devin'
]);
```

### Resource creation
Resources are defined using Tipsy's Service interface. See [[User-Defined-Services]] for more information. 

```php
$tipsy->service('User', [
	_id => 'id',
	_table => 'user'
]);
```

---

### Examples
Loading an item using route params

```php
// create the User model based on the resource class
$tipsy->service('User', [
	_id => 'id',
	_table => 'user'
]);
// load the user when the route is visited and display the user name
$tipsy->when('user/:id', function($Params, $User) {
	echo $User->load($Params->id)->name;
});
```