Миграции являются частью Консольного приложения и находятся в ```console/migrations```
* [Creating migrations](https://github.com/uniqcle/Yii2/wiki/Migration#creating-migrations)
* [An alternative way to create migrations](https://github.com/uniqcle/Yii2/wiki/Migration#an-alternative-way-to-create-migrations)
* [Application of migrations](https://github.com/uniqcle/Yii2/wiki/Migration#application-of-migrations)
* [List of all database access methods](https://github.com/uniqcle/Yii2/wiki/Migration#list-of-all-database-access-methods)
* [Example](https://github.com/uniqcle/Yii2/wiki/Migration#example)

### Creating migrations
Создание таблицы подписчики
```php
cd /var/www/yii2site.ru                        # Переходим в папку проекта
php yii migrate/create create_table_subscriber # Создаем миграцию, где create_table_subscriber - назв. миграции
```

В папке console/migration появился новый файл m190716_044922_create_table_subscribers.php
```php
use yii\db\Migration;

class m190716_044922_create_table_subscribers extends Migration
{

    public function safeUp()
    {
        $sql =  "CREATE TABLE `yii2advanced`.`subscribers` (
                  `id` INT(11) UNSIGNED NOT NULL,
                  `email` VARCHAR(45) NOT NULL,
                  PRIMARY KEY (`id`),
                  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE,
                  UNIQUE INDEX `email_UNIQUE` (`email` ASC) VISIBLE); "; 

        Yii::$app->db->createCommand($sql)->execute(); 

    }


    public function safeDown()
    {
        $sql = "DROP TABLE IF EXISTS `subscribers`;"; 

        Yii::$app->db->createCommand($sql)->execute(); 
    }
}
```

### An alternative way to create migrations ###

Создание таблицы подписчики
```php
php yii migrate/create create_subscribers_table  #где  create_<name_table>_table команда с названием таблицы
```
при этом создается файл m190716_073752_create_subscribers_table.php

```php
use yii\db\Migration;

class m190716_073752_create_subscribers_table extends Migration
{
    public function safeUp()
    {
        $this->createTable('{{%subscribers}}', [
            'id' => $this->primaryKey(),
            'email' => $this->string(200)
        ]);
    }

    public function safeDown()
    {
        $this->dropTable('{{%subscribers}}');
    }
}
```

### Application of migrations ###

```php
yii migrate                  # Для применения нескольких миграций  
yii migrate/up 2             # где 2 – число применяемых миграций
yii migrate/to 141018_180924 # Для применения определённой версии миграции где 141018_180924 – timestamp миграций
yii migrate/down [step]      # Команда для отката [step] – количество отменяемых миграций
yii migrate/redo [step]      # Для повторного применения миграции [step] – количество повторно применяемых миграций
yii migrate/history [limit]  # Просмотр примененных миграций [limit] – количество записей 
yii migrate/new [limit]      # Просмотр новых миграций, которые ещё не были применены. [limit] – кол-во записей
```
### List of all database access methods
```php
execute()     # выполнение SQL инструкции

# Работа с таблицами
createTable()   # создание таблицы
renameTable()   # переименование таблицы
dropTable()     # удаление таблицы
truncateTable() # удаление всех строк в таблице

# Работа со строками
insert()      # вставка одной строки
batchInsert() # вставка нескольких строк
update()      # обновление строк
delete()      # удаление строк

# Работа со столбцами
addColumn()    # добавление столбца
renameColumn() # переименование столбца
dropColumn()   # удаление столбца
alterColumn()  # изменения столбца

# Работа с первичными ключами
addPrimaryKey()  # добавление первичного ключа
dropPrimaryKey() # удаление первичного ключа

# Работа с внешними ключами
addForeignKey()  # добавление внешнего ключа
dropForeignKey() # удаление внешнего ключа

# Работа с индексами
createIndex() # создание индекса
dropIndex()   # удаление индекса
```


### Example: 
```php
use yii\db\Schema; 
use yii\db\Migration; 
class m151231_064302_create_organization_table extends Migration 
{ 
public function up() { 
            $tableOptions = null; 
            if ($this->db->driverName === 'mysql') {
            $tableOptions = 'CHARACTER SET utf8 COLLATE utf8_general_ci ENGINE=InnoDB';
        }
 
        $this->createTable('{{%organization}}', [
            'id' => $this->primaryKey(),
            'created_at' => $this->integer()->notNull(),
            'updated_at' => $this->integer()->notNull(),
            'name' => $this->string()->notNull(),
            'status' => $this->smallInteger()->notNull()->defaultValue(0),
        ], $tableOptions);
 
        $this->createIndex('idx_org_name', '{{%organization}}', 'name');
        $this->alterColumn ( '{{organization}}', 'updated_at', $this->integer() ); 
 
    }
 
    public function down()
    {
        echo "m151231_064302_create_organization_table cannot be reverted.\n";
        //$this->dropTable('{{%organization}}');
        return false;
    }
}
```

### Documentation
* [Типы данных для колонок](https://www.yiiframework.com/doc/api/2.0/yii-db-schemabuildertrait)
* [Класс Миграция](https://www.yiiframework.com/doc/api/2.0/yii-db-migration)
* [Миграции баз данных](https://yiiframework.com.ua/ru/doc/guide/2/db-migrations/)

### Дополнительные статьи и материалы
* [Проектирование БД](https://sawtech.ru/tehno-blog/rabota-s-yii2-proektirovanie-bazy-dannyh/)