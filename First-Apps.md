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