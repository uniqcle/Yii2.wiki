Создаем папку с проектом, напр. ```yii```
```
- docker
-- conf
-- database
-- Dockerfile

- web
-- файлы с проектом

- docker-compose.yml
```

Не забыть подправить файл конфига ```common/config/main-local.php``` ```mysql:host=db:3306;dbname=yii2advanced```
```php
return [
    'components' => [
        'db' => [
            'class' => 'yii\db\Connection',
            'dsn' => 'mysql:host=db:3306;dbname=yii2advanced',
            'username' => 'root',
            'password' => 'password',
            'charset' => 'utf8',


        ],
        'mailer' => [
            'class' => 'yii\swiftmailer\Mailer',
            'viewPath' => '@common/mail',
            // send all mails to a file by default. You have to set
            // 'useFileTransport' to false and configure a transport
            // for the mailer to send real emails.
            'useFileTransport' => true,
        ],
    ],
];
```
