
#### WorkBench Settings via Vagrant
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
C:\Projects\yii2advanced\www\WSw5U6\puphpet\files\dot\ssh\id_rsa  
# MySQL Hostname
127.0.0.1  
# MySQL Server Port
3306 
# Username 
yii2user 
# Password 
123456 
``` 

#### WorkBench Settings via Docker
```php
yii2-mysql        # Connection Name
Standard (TCP/IP) # Connection Method
127.0.0.1         # Hostname
9513              # Port
mysqluser         # Username
mysqluser         # Password
```

#### Apache Config ####

В папке ```frontend/web``` создаем файл ```.htaccess```, чтобы все запросы шли на index.php
```php
RewriteEngine on

    # Если запрашиваемая в URL директория или файл существуют обращаемся к ним напрямую
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    # Если нет - перенаправляем запрос на index.php
    RewriteRule . index.php
```

#### Включение Seo url ####

Раскомментируем блок ```urlManager``` в ```frontend/config/main.php```
```php
...
        'urlManager' => [
            'enablePrettyUrl' => true,
            'showScriptName' => false,
            'rules' => [
            ],
        ],
...
```