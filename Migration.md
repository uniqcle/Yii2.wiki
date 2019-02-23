### Создание миграций ###
Для создания файла миграции в папке с проектом создаем миграцию 
```php
php yii migrate/create create_table_subscribers 
```
где ``` create_table_subscribers ``` название самой миграции, что будет делать, т.е создавать таблицу подписчиков. 

появляется файл m190223_130854_create_table_subscribers.php в console/migrations.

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

#### Запуск миграции #### 
```php yii migrate/up 1``` запуск по одной миграции (предпочтительнее), чем

```php yii migrate/up ``` запуск всех миграции. Поскольку возникает меньше ошибок.

### Альтернативный способ создания миграций ###

#### Генерация миграция ####
```php
php yii migrate/create create_subscribers_table
```
где ```create_<name_table>_table``` команда с названием таблицы

при этом создается файл m190223_142500_create_posts_table.php
```php
use yii\db\Migration;

class m190223_142500_create_posts_table extends Migration
{
    public function safeUp()
    {
        $this->createTable('{{%posts}}', [
            'id' => $this->primaryKey(),
            'title' => $this->string(200),
            'text' => $this->string(),
            'author_id' => $this->integer(),
            'data' => $this->date("Y-m-d")
        ]);
    }
 
    public function safeDown()
    {
        $this->dropTable('{{%posts}}');
    }
}
```
#### Запуск миграции ####
```php yii migrate 1```

### Документация
* [Миграции баз данных](https://yiiframework.com.ua/ru/doc/guide/2/db-migrations/)