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
Настройки WorkBench
```php
# Connection Name  
yii2  
# Connection Method  
Standard TCP/IP over SSH  
# SSH Hostname
127.0.0.1:2222  
# SSH UserName 
vagrant  
# SSH Key File 
C:\yii\vagrantup\puphpet\files\dot\ssh\id_rsa  
# MySQL Hostname
127.0.0.1  
# MySQL Server Port
3306 
# Username 
yii2-remote  
# Password 
123456 
``` 

#### Конфигурирование Apache ####
файл .htaccess в frontend/web
```php
RewriteEngine on

    # Если запрашиваемая в URL директория или файл существуют обращаемся к ним напрямую
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    # Если нет - перенаправляем запрос на index.php
    RewriteRule . index.php
```