### First App ###

В папке ```frontend/controllers/``` создаем файл ```HelloWorldController.php```
```php
//Сначала указываем имя контроллера
namespace frontend\controllers;

//Базовый класс контроллера
use yii\web\Controller;

class HelloWorldController extends Controller
{
    public function actionIndex(){
        echo 'Hello, World!';
    }
}
```
Страница доступна по адресу ```http://yii2frontend.com/hello-world/```, 

а также  ```http://yii2frontend.com/hello-world/index```, где ```hello-world``` - Controller, а ```index``` - Action

##### Генерация View #####

в папке ```frontend/view/``` создаем папку ```hello-world```(название Контроллера) в ней файл ```index.php```(название Action'a)

HelloWorldController.php
```php
<?php

//Сначала указываем имя контроллера
namespace frontend\controllers;

//Базовый класс контроллера
use yii\web\Controller;

class HelloWorldController extends Controller
{
    public function actionIndex(){

        //Подключение View
        return $this->render('index');
    }
}
```

index.php
```php
echo 'Hello, World!';
```
