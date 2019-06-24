
### Installing YII2 

#### Настройки Vagrant через Puphpet
```php
# MACHINES
# Internal Identifier
yii               # ID машины, с которой будем работать в консоле с помощью команд Vagrant. Лучше кратко называть
# Hostname 
yii               # Имя машины, отображаемое в VirtualBox
# IP Address     
192.168.56.101    # IP адрес Виртуалки. Обычно для VirtualBox этот IP
# Memory
2048              # Добавляем память в мб
```
 
##### Forwarded ports
```Оставляем по-умолчанию```

##### Shared Folders
##### Folder Source   Folder Target
```c:/yii/www```      ```/var/www```

##### System Packages
```php-mbstring``` ```php-zip``` ```php-imagick```

##### Users & Groups
```Оставляем по-умолч.```

##### Locale
```Оставляем по-умолч.```

##### Firewall
```Оставляем по-умолч.```

##### Resolv
```Оставляем по-умолч.``` Позволяет указывать DNS-сервера для локально. машины. Но бывает из-за нее проблемы, поэтому лучше убрать 

##### Cron Jobs
```Оставляем по-умолч.```

##### Custom Files
```Оставляем по-умолч.```

##### Install Nginx
```Снимаем галочку```

#### Install Apache

##### Для Frontend
```php
# VIRTUAL HOSTS
# VHOST1
# Server Name (для Fronted)
yii2frontend.com

# Server Aliases
можно не ставить

# Document Root (для Frontend)
/var/www/project/frontend/web   # такой путь обусловлен структурой самого фреймворка

# VIRTUAL HOST DIRECTORY/LOCATION/FILES DIRECTIVES
# PHP_HTML
# Path
/var/www/project/frontend/web
```

##### для Backend
```php
# VIRTUAL HOSTS
# VHOST2
# Server Name  
yii2backend.com

# Document Root (для Backend)
/var/www/project/backend/web

# VIRTUAL HOST DIRECTORY/LOCATION/FILES DIRECTIVES
PHP_HTML_*
ADD -> Basic PHP
# Path
/var/www/project/backend/web

# Directory Index
index.php

# PHP_PHP_*
# Path
\.php$    # Для поддержки php-скриптов. Связываем Apache с fpm

# остальное по-умолч.
```

##### Let's Encrypt
```Оставляем по-умолч. Спец. программа, чтобы делать защещенные соединения для сайтов```

##### Install PHP
```
Composer можно поставить
Остальное все по-умолч. 
```

##### Ruby
```Оставляем по-умолч. Это требуется установщику```

##### Python
```Оставляем по-умолч.```

##### NODE.JS и Install MariaDB
```Оставляем по-умолч.```

##### Install MySQL
```php
# Version
5.7           # Версия MySql
# Root Password
root

# USERS
# USER1 
# Username
yii2user  
# Password
123456

# DATABASES
# DB Name
yii2advanced

# GRANTS
# User
yii2user  
# Database
*.*
# Privileges
ALL
```

##### Install PostgreSQL, MongoDB, Redis, SQLite, MailHog, Beanstalkd, RabbitMQ, Elastic Search #####
```Оставляем по-умолч.```

Далее скачиваем архив ```puphpet.zip``` с ```Vagrantfile```



#### Настройка Yii2

```php
composer global require "fxp/composer-asset-plugin:^1.3.1"   # Устанавливаем плагин. В последних версиях вроде можно не ставить

cd /var/www/project                                          # Переходим в папку с проектом

rm -rf *                                                     # Удаляем backend, frontend Они были созданы на время настройки проекта

composer create-project --prefer-dist yiisoft/yii2-app-advanced . # Ставим в текущую папку

php init                                                     # Запускаем инициализацию приложения

# в main-local.php меняем доступы к БД
cd common/config 
vim main-local.php     

php yii migrate                                              # Запускаем скрипт миграции, находясь в папке с проектом 

# Все! Проверяем yii2frontend.ru и yii2backend.ru
```


### Before Installing
```php
# Проверяем установленные apache, myslq, php
php - v                                                                     # Смотрим какая версия php
sudo apt-cache search php7-*                                                # Смотрим какие пакеты входят в php
#Устанавливаем необходимые пакеты
sudo apt-get install -y php7.0-gd 
sudo apt-get install php7.0-intl
sudo apt-get install php7.0-xsl
sudo apt-get install php7.2-xml
sudo apt-get install php7.2-mbstring
sudo service apache2 reload                                                 #Можно перезагрузить apache 
```
* [Настройки APACHE](http://deepark.ru/post_17_%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0+%D1%80%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D0%BE%D0%B3%D0%BE+%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0+%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F+YII2.html)

* [Настройки NGINX](https://github.com/uniqcle/Yii2/wiki/Nginnx-config-for-Yii-2-Advanced-App-Template-(subdomains))

### Simple Install
Можно на сам сервер
```php
curl -sS http://getcomposer.org/installer | php            # Скачаем архив composer
sudo mv composer.phar /usr/local/bin                       # Переместим в /usr/local/bin Для удобного вызова с командом строки
composer global require "fxp/composer-asset-plugin:~1.3"   # Для установки yii2 понадобится плагин 

////////////////////////////////////
# Установка Базового шаблона (фронт) 
////////////////////////////////////
composer create-project --prefer-dist yiisoft/yii2-app-basic mysite # Создать каталог mysite и заполнить его базовым шаблоном приложения
php -S localhost:8000 -t mysite/web/                        #После того как composer закончит устанавливать, запускаем встроенный веб-сервер
http://localhost:8000                                       # Сайт доступен по данному адресу

///////////////////////////////////////////////
# Работа с Advanced шаблоном (фронтен и бекенд)
///////////////////////////////////////////////
# Установка сайта mysite-advanced с продвинутым шаблоном
composer create-project --prefer-dist yiisoft/yii2-app-advanced project 

# Далее переходим в папку с сайта и выполним инициализацию приложения командой init. Спросит в каком режиме хотим работать
cd mysite-advanced
./init

# Создадим БД для расширенного шаблона
mysql -u root -p
create database mysite_advanced; 

# Создаем нового пользователя БД, у кот. будет удаленный доступ. 
mysql -uroot –p                                   #Заходим в БД под root
CREATE USER 'yii2'@'localhost' IDENTIFIED BY '123456';

CREATE USER 'yii2'@'%' IDENTIFIED BY '123456';    #Для удалённого доступа. Знак %
#Даем права
GRANT ALL ON *.* TO 'yii2'@'localhost';
GRAnT ALL ON *.* TO 'yii2'@'%';

# Для того, чтобы сайт работал с БД, необходимо отредактировать файл. Имя БД, пользователь, пароль
cd common/config/main-local.php

# Затем запускаем миграцию
./yii migrate 

# Сделаем доступным обе стороны веб приложения, запустив веб-сервер. Перейдя в папку приложения и открыв 2 терминала
php -S localhost:8021 -t frontend/web 
php -S localhost:8022 -t backend/web 
```