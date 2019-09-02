3 процедуры взаимосвязаны:

* Сначала определяют имя (логин или номер) – идентификация
* Затем проверяют пароль (ключ или отпечаток пальца) – аутентификация
* И в конце предоставляют доступ – авторизация

Подробно: [Идентификация, аутентификация, авторизация](http://it-uroki.ru/uroki/bezopasnost/identifikaciya-autentifikaciya-avtorizaciya.html)

Вход на сайт
```
- username // Идентификация
- password // Аутентификация
```
Логин:
```
1) Ввод данных в форму, отправить
2) Загрузка данных в модель
3) Валидиация
   3.1 Используя username, найти запись в БД
   3.2 Сверить пароль в записи БД и пароль из формы
4) Запомнить пользователя
```
Контроллер ```frontend\controllers\UserController.php```
```php
namespace frontend\controllers;

use Yii; 
use frontend\models\forms\SignupForm; 
use frontend\models\forms\LoginForm; 

class UserController extends \yii\web\Controller
{
	//Register
	public function actionSignup()
    {	
    	$model = new SignupForm(); 

    	if($model->load( Yii::$app->request->post() ) && $model->save() ){

    		Yii::$app->session->setFlash('success', 'New user added!'); 

    		return $this->redirect(['site/index']); 
    	}

        return $this->render('signup', [
        	'model' => $model
        ]);
    }

    //LogIn
    public function actionLogin()
    {

    	$model = new LoginForm();

    	if( $model->load( Yii::$app->request->post() ) && $model->login() ){

    		return $this->redirect(['site/index']); 

    	} 

        return $this->render('login', [
        	'model' => $model
        ]);
    }

    //LogOut
    public function actionLogout(){

    	Yii::$app->user->logout(); 

    	return $this->redirect(['site/index']); 
    }
}
```