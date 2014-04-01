Temporal uses "PHP Constants" to define various features and functions. Below you will find all the global config constants supported in your "/site/config.inc.php" file. These are only the Global options, individual modules and pages will have there own. 


To set a constant use the following syntax:
```php
define('A_CONTSTANT_NAME', 'avalue');
```

When writing a module/page use the following syntax to define a default constant:

```php
if (!defined('A_CONTSTANT_NAME')) {
    define('A_CONTSTANT_NAME', 'avalue');
}
```



[TODO]