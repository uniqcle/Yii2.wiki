Миграции являются частью Консольного приложения и находятся в ```console/migrations```

### Создание миграций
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

#### Запуск миграции #### 
```php
php yii migrate/up 1  # запуск по одной миграции (предпочтительнее), чем
php yii migrate/up    # запуск всех миграции. Поскольку возникает меньше ошибок 
``` 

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
### Применение миграций ###
Для применения миграций используется команда:
```php
yii migrate      // Для применения нескольких миграций  

yii migrate/up 2 //где 2 – число применяемых миграций

# Для применения определённой версии миграции используется команда:

yii migrate/to 141018_180924 //где 141018_180924 – timestamp миграций

# Команда для отката миграции

yii migrate/down [step]     //[step] – количество отменяемых миграций

# Для повторного применения миграции применяется команда

yii migrate/redo [step]     //[step] – количество повторно применяемых миграций

#Просмотр примененных миграций:

yii migrate/history [limit] //[limit] – количество выводимых записей 

# Просмотр списка новых миграций, которые ещё не были применены:

yii migrate/new [limit]     //[limit] – количество выводимых записей
```

### Документация
* [Миграции баз данных](https://yiiframework.com.ua/ru/doc/guide/2/db-migrations/)
* [Миграции](https://github.com/yiisoft/yii2/blob/master/docs/guide-ru/db-migrations.md)