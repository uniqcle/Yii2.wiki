Безопасность - это процесс. Актуальные на сегодня знания, завтра могут быть устаревшими. 
### Server 
Меняем содержимого заголовков Apache ```Networks -> Server: Apache/2.4.29 (Ubuntu) ```

```https://httpd.apache.org/docs/2.4/mod/core.html#servertokens```

Устанавливаем ```ServerTokens Prod``` в ```etc/apache2/apache2.conf```

Перезагружаем apache

### Errors
Отключаем ошибки
```frontend\web\index.php```

Меняем с 
```php
defined('YII_DEBUG') or define('YII_DEBUG', true);
defined('YII_ENV') or define('YII_ENV', 'dev');
...
```
на
```php
defined('YII_DEBUG') or define('YII_DEBUG', false);
defined('YII_ENV') or define('YII_ENV', 'prod');
...
```
### DEBUG
Отключаем debug
```frontend\config\main-local.php```
```php
/*if (!YII_ENV_TEST) {
    // configuration adjustments for 'dev' environment
    $config['bootstrap'][] = 'debug';
    $config['modules']['debug'] = [
        'class' => 'yii\debug\Module',

    ];

    $config['bootstrap'][] = 'gii';
    $config['modules']['gii'] = [
        'class' => 'yii\gii\Module',
        'allowedIPs' => ['*'],
    ];
    $config['modules']['debug']['allowedIPs'] = ['*'];
}*/
```