* [In Controller]()
* [In Model]()
* [Service as Component]()

1. Назвать событие. 
Например, "Пользователь зарегестрировался"
2.  Создать действие/обработчик
3.  Навешать этот обработчик на событие
4.  Вызвать выполнение события

### In Controller 
навешиваем действия к событию
```frontend\controllers\UserController.php```
```php
namespace frontend\controllers;

use Yii; 
use frontend\models\forms\SignupForm; 
use frontend\models\forms\LoginForm; 
use frontend\models\User; 

class UserController extends \yii\web\Controller
{
    public function actionSignup(){	
    ...
    }

    public function actionLogin(){
    ...
    }

    public function actionLogout(){
    ...
    }

    public function actionEvents(){

         $user = new User(); 

         //СОЗДАЕМ И НАВЕШИВАЕМ ДЕЙСТВИЯ К СОБЫТИЮ 
         //В ней методы навызывания и отвязывания действий по отношению к событию on(), off()
         //on(Название события, само действие, кот. нужно сделать после этого события)
         $user->on(USER::USER_REGISTERED, function($event){
            var_dump($event->name);    //Выводит названия события
            var_dump($event->sender); //Та модель, в кот. было взывано событие
            var_dump($event->data);    // Доп. инфа, передается 3-м параметром после действия. Строка, массив, др. объект
            var_dump('Вызов события 1'); 
         }, 'Дополнительная информация'); 

         //Действия можно передать 4-мя способами
         #1 Callback. Как выше

         #2 Передать объект, 2-й параметр - метод в этом объекте
         $user->on(USER::USER_REGISTERED, [$user, 'methodFromObject']); 

         #3 Если в другой модели. 
         //Путь к этому классу и название статичного метода
         $user->on(USER::USER_REGISTERED, ['frontend\models\User', 'staticMethodFromClass']); 

         #4 Использование глобальных ф-ий PHP
         $user->on(USER::USER_REGISTERED, 'get_class' ); 

         //ВЫЗОВ СОБЫТИЯ
         $user->trigger(USER::USER_REGISTERED); 

    }
}
```
В модели User ```frontend\models\User.php```
```php
namespace frontend\models;

use Yii;
use yii\web\IdentityInterface; 

class User extends \yii\db\ActiveRecord implements IdentityInterface
{

    //НАЗЫВАЕМ СОБЫТИЕ
    //Константа с названием события
    const USER_REGISTERED = 'user registered'; 

    public static function tableName(){
        return 'user';
    }


    public function rules(){
    ...
    }

   ...
    public function methodFromObject($event){
        var_dump('Вызов события 2'); 
        $event->handled = true;      //После этого дальнейшие действия в события прекращаются.
    }

    public static function staticMethodFromClass(){
        var_dump('Вызов события 3'); 
    }
...
}
```
### In Model

В методе init() навешиваем действия к событию

```frontend\controllers\UserController.php```
```php
namespace frontend\controllers;

use Yii; 
use frontend\models\forms\SignupForm; 
use frontend\models\forms\LoginForm; 
use frontend\models\User; 

class UserController extends \yii\web\Controller
{
	
    public function actionSignup(){ }
    public function actionLogin(){ }

    public function actionLogout(){
    }

    public function actionEvents(){
         $user = new User(); 
         $user->userRegistered(); 
      }
}
```
Модель ```frontend\models\User.php```
```php
namespace frontend\models;

use Yii;
use yii\web\IdentityInterface; 

class User extends \yii\db\ActiveRecord implements IdentityInterface
{

    //НАЗЫВАЕМ СОБЫТИЕ
    //Константа с названием события
    const USER_REGISTERED = 'user registered'; 

    public function init(){
        //СОЗДАЕМ И НАВЕШИВАЕМ ДЕЙСТВИЯ К СОБЫТИЮ 
         //В ней методы навызывания и отвязывания действий по отношению к событию on(), off()
         //on(Название события, само действие, кот. нужно сделать после этого события)
         $this->on(USER::USER_REGISTERED, function($event){
            var_dump($event->name);    //Выводит названия события
            var_dump($event->sender); //Та модель, в кот. было взывано событие
            var_dump($event->data);    // Доп. инфа, передается 3-м параметром после действия. Строка, массив, др. объект
            var_dump('Вызов события 1'); 
         }, 'Дополнительная информация'); 

         //Действия можно передать 4-мя способами
         #1 Callback. Как выше

         #2 Передать объект, 2-й параметр - метод в этом объекте
         $this->on(USER::USER_REGISTERED, [$this, 'methodFromObject']); 

         #3 Если в другой модели. 
         //Путь к этому классу и название статичного метода
         $this->on(USER::USER_REGISTERED, ['frontend\models\User', 'staticMethodFromClass']); 

         #4 Использование глобальных ф-ий PHP
         $this->on(USER::USER_REGISTERED, 'get_class' ); 
    }

    
    public function userRegistered(){
         //ВЫЗОВ СОБЫТИЯ
         $this->trigger(USER::USER_REGISTERED); 
    }

    public function methodFromObject($event){
        var_dump('Вызов события 2'); 
        $event->handled = true;      //После этого дальнейшие действия в события прекращаются.
    }

    public static function staticMethodFromClass(){
        var_dump('Вызов события 3'); 
    }


    public static function tableName(){
        return 'user';
    }
    ...
```
### Service as Component