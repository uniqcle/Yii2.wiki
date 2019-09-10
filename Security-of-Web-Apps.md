Безопасность - это процесс. Актуальные на сегодня знания, завтра могут быть устаревшими. 
### Server 
Меняем содержимого заголовков Apache ```Networks -> Server: Apache/2.4.29 (Ubuntu) ```

```https://httpd.apache.org/docs/2.4/mod/core.html#servertokens```

Устанавливаем ```ServerTokens Prod``` в ```etc/apache2/apache2.conf```

Перезагружаем apache

### Debug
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