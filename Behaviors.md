### Not optimal
```php
namespace frontend\controllers\lib;

use Yii; 
use frontend\models\lib\Author; 

class AuthorController extends \yii\web\Controller
{
    
    //ПРОСМОТР
    public function actionIndex()
    {
        //1. СПОСОБ
        //Проверка доступа к экшену
        if( Yii::$app->user->isGuest ){
            return $this->redirect(['user/login']); 
        }

        ...
    }


    //СОЗДАНИЕ НОВОГО АВТОРА
    public function actionCreate()
    {
        //2. СПОСОБ
        $this->checkAccess(); 

        ...
    }

    ...
    //Метод проверки доступа
    public function checkAccess(){
        if( Yii::$app->user->isGuest ){
            return $this->redirect(['user/login']);  
        }
    }
}
```
### Optimal

**Поведение**
1. Описать класс поведения
2. Подключить поведение к компоненту

Создаем папку ```behaviors``` в папке ```frontend/controllers```. Эти поведения будут относиться к контроллерам. 