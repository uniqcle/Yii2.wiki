#### Создание миграций ####
Для создания миграции в папке с проектом создаем миграцию 
```php
php yii migrate/create create_table_subscribers 
```
где ``` create_table_subscribers ``` название самой миграции, что будет делать, т.е создавать таблицу подписчиков. 

#### Генерация миграция ####
```php
php yii migrate/create create_subscribers_table
```
где ```create_<name_table>_table``` команда с названием таблицы

### Документация
* [Миграции баз данных](https://yiiframework.com.ua/ru/doc/guide/2/db-migrations/)