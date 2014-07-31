## Install Using Composer
Install Composer if you haven't already. I prefer to install globally so you can use the command **composer** from anywhere in your shell.

**On OSX**
```sh
cd /usr/local/bin
curl -sS https://getcomposer.org/installer | php
mv composer.phar composer
```

Everyone else can [Download Composer](https://getcomposer.org/) here, and [Read how to install](https://getcomposer.org/doc/00-intro.md#using-the-installer).

##### Add tipsy to your composer.json
```javascript
"require": {
  "arzynik/tipsy": "dev-master"
}
```

##### Run the composer install command
```sh
composer install
```

This is automagicly install Tipsy and the autoload dependency if you need it.

#### Manual

1. Copy **Tipsy.php** to your library path.

2. Include the Tipsy library:

```php
require_once 'Tipsy.php';
```

3. Do shit.