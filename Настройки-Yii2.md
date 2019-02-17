#### Включение модуля отладчика frontend/config/main-local.php
```php
 $config['bootstrap'][] = 'debug';
    $config['modules']['debug'] = [
        'class' => 'yii\debug\Module',
         'allowedIPs' => ['*', '::1'],  # Включаем все IP
    ];
```
#### Подключаем WorkBench ####
https://youtu.be/hdsAonACW0g?t=212 
```php
# Создаем нового пользователя БД, у кот. будет удаленный доступ. 
mysql -uroot –p                                   #Заходим в БД под root
CREATE USER 'yii2'@'localhost' IDENTIFIED BY '123456';

CREATE USER 'yii2-remote'@'%' IDENTIFIED BY '123456';    #Для удалённого доступа. Знак %
#Даем права
GRANT ALL ON *.* TO 'yii2'@'localhost';
GRAnT ALL ON *.* TO 'yii2-remote'@'%';
```
SSH kye File для WorkBench C:\yii\vagrantup\puphpet\files\dot\ssh\id_rsa.pub
