В файле ```frontend/config/main.php```
### YANDEX

если акк на яндексе/почта через яндекс приходит.

```php
...
 'mailer' => [
                    'class' => 'yii\swiftmailer\Mailer',
                    'viewPath' => '@common/mail',
                    'transport' => [
                        'class' => 'Swift_SmtpTransport',
                        'host' => 'smtp.yandex.ru',
                        'username' => 'uniqcle@yandex.ru',
                        'password' => '2207kirill',
                        'port' => '465',
                        'encryption' => 'ssl', // у яндекса SSL
                    ],
         
                    'useFileTransport' => false, // будем отправлять реальные сообщения, а не в файл
                ],
...
```
В контроллере 
```php
...
$result = Yii::$app->mailer->compose()
	            ->setFrom('uniqcle@yandex.ru') 
	            ->setTo('uniqcle@yandex.ru') // кому отправляем - реальный адрес куда придёт письмо формата asdf @asdf.com
	            ->setSubject('Новая заявка на сайте Спецназ') // тема письма
	            ->setTextBody("Поступило сообщение от  "
	                    . "Текст сообщения:  ") // текст письма без HTML
	            ->setHtmlBody("<br><i>Поступило сообщение от</i> " // текст с HTML
	                    . "<br><i>Текст сообщения:</i><br>  ")
	            ->send();
...
```