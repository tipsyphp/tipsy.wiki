**.phtml** differs from **.php** in that it is primarily for templating and views rather than scripts or code. The language itself is the same, however in phtml, it is mostly html, rather than php. This helps separate your types of code so that frontend and backend developers can better find what they need.

#### PHP Short Tags

Because most of the code is html, it is common to use [Short Tags](http://php.net/manual/en/language.basic-syntax.phptags.php).

```phtml
<?php echo $something ?>			// A normal opening tag, output, and closing
<?=$something?>						// A short tag, output, and closing
```

For more information on how to enable them if you don't already have them, see [PHP Short Tags](https://github.com/tipsyphp/tipsy/wiki/Server-Config#php-short-tags)

#### Alternative syntax for control structures
Reading html and looking for closing braces, it can be a pain. I recommend using the [alternative syntax](http://php.net/manual/en/control-structures.alternative-syntax.php) to make the code more readable.

###### Normal syntax
```phtml
<? if (1 == 1) { ?>
	Duh.
<? } ?>
```

###### Alternative syntax
```phtml
<? if (1 == 1) : ?>
	Duh.
<? endif; ?>
```




## Examples

#### PHP only example

```php
// assign the data
$friends = ['bob','jim','katie'];

// loop through the data and output
echo '<div class="friends">';

foreach ($friends as $friend) {
	echo '<b>'.$friend.'<b> is my friend.<br>';
}

echo '</div>';
```

#### PHP & PHTML Example

###### friends.php
```php
$Scope->friends = ['bob','jim','katie'];
$Scope->display('friends');
```

###### friends.phtml
```phtml
<div class="friends">
	<? foreach ($friends as $friend) : ?>
		<b><?=$friend?><b> is my friend.<br>
	<? endforeach ; ?>
</div>
```