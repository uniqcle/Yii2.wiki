### Aliases
Используется для работы с путями

**Определение**: ```Yii::setAlias('@files', '/var/www/project/upload/files');```

**Вызов**: ```Yii::getAlias('@files').'/test2'```

```php
namespace frontend\controllers; 

use Yii; 
use yii\web\Controller; 

class AliasController extends Controller 
{

	public function actionTest(){

		//Работаете с определенным путем /var/www/project/upload/files
		//Создаем папку test1
		$result = mkdir('/var/www/project/upload/files/test1');
		
			debug($result); 

		//Создаем папку test2 с помощью псевдонима
		Yii::setAlias('@files', '/var/www/project/upload/files');

		$result = mkdir( Yii::getAlias('@files').'/test2' );

			debug($result);
	}
}
```

Настройка псевдонима в конфигурации приложения
```php
'components' => [
...
    ],
    'params' => $params,
    'aliases' => [
         '@files' => '/var/www/project/upload/files',
         '@photos' => '@files/photos'    
     ]
```

Заранее определенные псевдонимы
```php
echo Yii::getAlias('@app');      # /var/www/project/frontend
echo Yii::getAlias('@yii');      # /var/www/project/vendor/yiisoft/yii2
echo Yii::getAlias('@runtime');  # /var/www/project/frontend/runtime
echo Yii::getAlias('@vendor');   # /var/www/project/vendor
echo Yii::getAlias('@webroot');  # /var/www/project/frontend/web
echo Yii::getAlias('@web');      //не работает
```

Документация 
 * [Псевдонимы](https://yiiframework.com.ua/ru/doc/guide/2/concept-aliases/)

### Assets
Файл, кот. может подключаться в веб-странице
