##### Properties
Свойство ```язык сайта``` в ```frontend/config/main.php```
```php
...
return [
    'id' => 'app-frontend',
    'basePath' => dirname(__DIR__),
    'bootstrap' => ['log'],
    'controllerNamespace' => 'frontend\controllers',
    'language'=>'ru',
    'components' => [
...
```

Свойство ```параметры приложения``` в файле ```frontend/config/params.php```
```php
return [
    'adminEmail' => 'admin@example.com',
];
```
Вызов в любом месте приложения. Напр, в контроллере. 
```php
use Yii; 
...
$email = Yii::$app->params["adminEmail"]; 
...
```


##### Components