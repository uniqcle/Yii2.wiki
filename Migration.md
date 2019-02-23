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

#### Пример файла миграции ####
```php
use yii\db\Migration;

class m190223_130854_create_table_subscribers extends Migration
{
    public function safeUp()
    {
        $sql = "CREATE TABLE subscribers (order_id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT, amount DOUBLE );"; 
        Yii::$app->db->createCommand($sql)->execute();
    }

    public function safeDown()
    {
        $sql = "DROP TABLE subscribers;"; 
        Yii::$app->db->createCommand($sql)->execute();
    }
}

```

### Документация
* [Миграции баз данных](https://yiiframework.com.ua/ru/doc/guide/2/db-migrations/)