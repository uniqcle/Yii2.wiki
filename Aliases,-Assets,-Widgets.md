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
Создаем новый контроллер ```frontend/controllers/GalleryController.php```
```php
namespace frontend\controllers; 

use yii\web\Controller; 

class GalleryController extends Controller 
{

	public function actionIndex(){

		return $this->render('index'); 

    }
}
```
Временно отключаем debugger в ```frontend/config/main-local.php``` чтоб не выводились лишние скрипты
```php
    /*$config['bootstrap'][] = 'debug';
    $config['modules']['debug'] = [
        'class' => 'yii\debug\Module',
    ];*/
```
Отключаем некоторые ассеты, кот. по умолчанию. Отключаем js-файлы, в некот. определенных пакетах. В секцию ```components``` в файле ```frontend/config/main.php``` вставляем
```php
        'assetManager' => [
            'bundles' => [
                'yii\web\JqueryAsset' => [
                    'js'=>[]
                ],
                'yii\web\YiiAsset' => [
                    'js'=>[]
                ],
                'yii\bootstrap\BootstrapPluginAsset' => [
                    'js'=>[]
                ],
            ],
        ],
```
Создаем вью ```frontend/views/gallery/index.php```
```php
<h1>Gallery</h1>

<div class="portfolioFilter">

	<a href="#" data-filter="*" class="current">All Categories</a>
	<a href="#" data-filter=".people">People</a>
	<a href="#" data-filter=".places">Places</a>
	<a href="#" data-filter=".food">Food</a>
	<a href="#" data-filter=".objects">Objects</a>

</div>

<div class="portfolioContainer">

	<div class="objects">
		<img src="/files/photos/watch.jpg" alt="image">
	</div>
	
	<div class="people places">
		<img src="/files/photos/surf.jpg" alt="image">
	</div>	

	<div class="food">
		<img src="/files/photos/burger.jpg" alt="image">
	</div>
	
	<div class="people places">
		<img src="/files/photos/subway.jpg" alt="image">
	</div>

	<div class="places objects">
		<img src="/files/photos/trees.jpg" alt="image">
	</div>

	<div class="people food objects">
		<img src="/files/photos/coffee.jpg" alt="image">
	</div>

	<div class="food objects">
		<img src="/files/photos/wine.jpg" alt="image">
	</div>	
	
	<div class="food">
		<img src="/files/photos/salad.jpg" alt="image">
	</div>	
	
</div>
```