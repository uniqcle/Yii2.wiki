### Before Installing
```php
# Проверяем установленные apache, myslq, php
php - v                                                                     # Смотрим какая версия php
sudo apt-cache search php7-*                                                # Смотрим какие пакеты входят в php
#Устанавливаем необходимые пакеты
sudo apt-get install -y php7.0-gd, php7.0-intl, php7.0-xsl, php7.0-mbstring, php7.0-mysql 
sudo service apache2 reload                                                 #Можно перезагрузить apache 
```

### Installing YII2 
[Установка ч/з Vagrant](https://www.youtube.com/watch?v=cJR4OZIHEc8)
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
composer create-profect --prefer-dist yiisoft/yii2-app-advanced mysite-advanced 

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