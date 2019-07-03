###   Properties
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


###  Components
Создаем новый класс в ```frontend/components/StringHelper.php```
```php
namespace frontend\components;

class StringHelper
{
    //Укорачивание текста. На входе принимает какой-то аргумент
    public function getShort($string){

        return substr($string, 0, 20);
    }
}
```

Затем используем этот класс в модели ```News``
```php
namespace frontend\models;

use Yii;
use frontend\components\StringHelper;

class News
{
    public static function  getNewsList($maxNewsInList){

        $maxNewsInList = intval($maxNewsInList);

        $sql = "SELECT * FROM news LIMIT ".$maxNewsInList;
        $result =  Yii::$app->db->createCommand($sql)->queryAll();

        //Создаем экземпляр класса StringHelper
        $helper = new StringHelper();

        if(!empty( $result ) && is_array( $result )){

            //Использование компонента StringHelper
            foreach($result as &$item):
                $item['content'] = $helper->getShort( $item['content'] );
            endforeach;

        }

        return $result;

}
}
```
