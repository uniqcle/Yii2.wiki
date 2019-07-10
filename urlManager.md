### Принцип работы urlManager
| Страница на сайта | Адрес страницы | Обработчик запроса | Маршрут (route)|
| ----------------- |:-------------:|:-------------:| -----:|
| Главная           | / |Метод actionIndex() в классе SiteController |site/index |
| О компании        | /about |Метод actionAbout() в классе SiteController |site/about |
| Все новости       | /news |Метод actionList() в классе NewsController   |news/list |

Роль urlManager - это найти подходящий маршрут согласно правилам  и передать работу в соответствующий обработчик. ```/frontend/config/main.php``` 
```php
# Прописываем маршруты
...
'urlManager' => [
            'enablePrettyUrl' => true,
            'showScriptName' => false,
            'rules' => [
                 '/'     => 'site/index',
                 'about' => 'site/about'
                 'news'  => 'news/list'
            ],
        ],
...
```

### urlManager Setup

Чтобы настроить urlManager, необходимо:
 
1. Перенаправить все запросы на Front Controller (файл index.php) 
[Apache Config](https://github.com/uniqcle/Yii2/wiki/%D0%94%D0%BE%D0%BF.-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-Yii2#apache-config)

2. Настроить компонент urlManager в конфигурации приложения 
```/var/www/[site_name]/frontend/config/main.php``` 
 ```php
...
'rules' => [
                 'novosti'  => 'news/list'
            ],
...
```

### Пример работы с urlManager
В файле ```/frontend/config/main.php``` вносим правки ```'novosti/<id:\d+>' => 'news/view'``` id будет поступать в Controller
```php
'rules' => [
              'novosti' => 'news/index', 
              'novosti/<id:\d+>' => 'news/view'
            ],
```
В ```NewsController```
```php
namespace frontend\controllers; 

use yii\web\Controller; 
use frontend\models\News; 

class NewsController extends Controller 
{
	public function actionIndex(){
		
		$newsItems = News::getNews(); 

		return $this->render('index', [
			'newsItems' => $newsItems, 
		]); 

	}

	public function actionView($id){
 
		$item = News::getNewsItem($id); 

		return $this->render('view', [
			'item' => $item,
		]); 
	}
}
```
В модели ```News```
```php
namespace frontend\models; 
use Yii; 
class News 
{
	public static function getNews(){
		$sql = "SELECT * FROM news "; 

		return Yii::$app->db->createCommand($sql)->queryAll(); 
	}

	public static function getNewsItem($id){
		$sql = "SELECT * FROM news WHERE id=".$id; 

		return Yii::$app->db->createCommand($sql)->queryOne(); 
	}
}
```
В виде ```index```
```php

<?php foreach($newsItems as $item): ?>

<h2> <a href = "/novosti/<?=$item["id"]; ?>"> <?=$item['title']; ?> </a> </h2>

<p><?=$item['content']; ?></p>

<?php endforeach; ?>

# Без параметров

<?php echo Yii::$app->urlManager->createUrl(['news/index']);  ?>


# с передачей параметров
<?php Yii::$app->urlManager->createUrl(['news/view', 'id' => $item['id']]);  ?>


<?php foreach($newsItems as $item): ?>

<h2> <a href = "<?php echo Yii::$app->urlManager->createUrl(['news/view', 'id' => $item['id']]);  ?> ">
	 <?=$item['title']; ?> 
	</a> 
</h2>

<p><?=$item['content']; ?></p>

<?php endforeach; ?>
```
В виде ```view```
```php
<h2><?=$item["title"]; ?></h2>
<p><?=$item["content"]; ?></p>
```