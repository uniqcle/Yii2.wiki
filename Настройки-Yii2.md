#### Включение модуля отладчика frontend/config/main-local.php
```php
 $config['bootstrap'][] = 'debug';
    $config['modules']['debug'] = [
        'class' => 'yii\debug\Module',
         'allowedIPs' => ['*', '::1'],  # Включаем все IP
    ];
```