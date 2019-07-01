##### Properties
Свойство ```язык сайта``` в ```frontend/config/main.php```
```php
...
return [
    'id' => 'app-frontend',
    'basePath' => dirname(__DIR__),
    'bootstrap' => ['log'],
    'controllerNamespace' => 'frontend\controllers',
    'language'=>'ru-Ru',
    'components' => [
...
```

Свойство ```параметры приложения``` в файле ```frontend/config/params.php```
```php
return [
    'adminEmail' => 'admin@example.com',
];
```
Вызов
```php
```


##### Components