### Установка YII2 
```php
curl -sS http://getcomposer.org/installer | php            # Скачаем архив composer
sudo mv composer.phar /usr/local/bin                       # Переместим в /usr/local/bin Для удобного вызова с командом строки
composer global require "fxp/composer-asset-plugin:~1.3"   # Для установки yii2 понадобится плагин 
composer create-project --prefer-dist yiisoft/yii2-app-basic mysite # Создать каталог и заполнить его базовым шаблоном приложения
php -S localhost:8000 -t mysite/web/                        #После того как composer закончит устанавливать, запускаем встроенный веб-сервер
```