В инициализирующей миграции ```console\migrations\*_init.php``` создается таблица ```user```. 

При необходимости на основе ее создаем таблицу ```user``` (если ранее не была создана). 

#### Удаляем
```
common\models\LoginForm.php
common\models\User.php

frontend\config\main.php
...
        'user' => [
            'identityClass' => 'common\models\User',
            'enableAutoLogin' => true,
            'identityCookie' => ['name' => '_identity-frontend', 'httpOnly' => true],
        ],
...

frontend\models\SignupForm.php
frontend\models\ResetPasswordForm.php
frontend\models\PasswordResetRequestForm.php

controllers\SiteController.php
...
            'access' => [
                'class' => AccessControl::className(),
                'only' => ['logout', 'signup'],
                'rules' => [
                    [
                        'actions' => ['signup'],
                        'allow' => true,
                        'roles' => ['?'],
                    ],
                    [
                        'actions' => ['logout'],
                        'allow' => true,
                        'roles' => ['@'],
                    ],
                ],
            ],
...
+
actionLogin()
actionLogout()
actionSignup()
actionRequestPasswordReset()
actionResetPassword($token)
actionVerifyEmail($token)
actionResendVerificationEmail()

views\site\login.php
views\site\requestPasswordResetToken.php
views\site\resendVerificationEmail.php
views\site\resetPassword.php
views\site\signup.php
```

При возникновении ошибки ```User::identityClass must be set ``` в ```frontend\views\layouts\main.php``` комментируем блок 
```php
...
if (Yii::$app->user->isGuest) {
        $menuItems[] = ['label' => 'Signup', 'url' => ['/site/signup']];
        $menuItems[] = ['label' => 'Login', 'url' => ['/site/login']];
    } else {
        $menuItems[] = '<li>'
            . Html::beginForm(['/site/logout'], 'post')
            . Html::submitButton(
                'Logout (' . Yii::$app->user->identity->username . ')',
                ['class' => 'btn btn-link logout']
            )
            . Html::endForm()
            . '</li>';
    }
...
```
### Registration
```frontend\controllers\UserController.php```
```php
namespace frontend\controllers;

use Yii; 
use frontend\models\forms\SignupForm; 

class UserController extends \yii\web\Controller
{

    public function actionSignup()
    {

    	$model = new SignupForm(); 

    	if( $model->load( Yii::$app->request->post() ) && $model->save() ){

    		Yii::$app->session->setFlash('success', 'User Succefull Registered!'); 

    		return $this->redirect(['site/index']); 
    	}

        return $this->render('signup', [
        	'model' => $model
        ]);
    }


    public function actionLogin()
    {
        return $this->render('login');
    }

}
```