Работают в фоновом режиме: 
* Отправка отчетов
* Сбор статистики
* Еженедельная отправка почты 
### Простое консольное приложение

```console/controllers/MailerController.php```
```php
namespace console\controllers; 

use yii\console\Controller; 

class MailerController extends Controller
{
	public function actionSend(){
		echo 'Hello, world!'; 
	}
}
```
Затем переходим на сервер в папку приложения ```/var/www/project``` 

запускаем ```php yii mailer/send```, где ```mailer```-Controller, а ```send``` - action. 

> Если собралось много контроллеров и экшенов, то чтобы вывести весь список ```php yii```
