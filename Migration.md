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

### Запуск миграции 

```php
php yii migrate/up 1  # запуск по одной миграции (предпочтительнее), чем
php yii migrate/up    # запуск всех миграции. Поскольку возникает меньше ошибок 
``` 

### Альтернативный способ создания миграций ###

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

### Применение миграций ###

```php
yii migrate                  # Для применения нескольких миграций  
yii migrate/up 2             # где 2 – число применяемых миграций
yii migrate/to 141018_180924 # Для применения определённой версии миграции где 141018_180924 – timestamp миграций
yii migrate/down [step]      # Команда для отката [step] – количество отменяемых миграций
yii migrate/redo [step]      # Для повторного применения миграции [step] – количество повторно применяемых миграций
yii migrate/history [limit]  # Просмотр примененных миграций [limit] – количество записей 
yii migrate/new [limit]      # Просмотр новых миграций, которые ещё не были применены. [limit] – кол-во записей
```

### Документация
* [Миграции баз данных](https://yiiframework.com.ua/ru/doc/guide/2/db-migrations/)
* [Миграции](https://github.com/yiisoft/yii2/blob/master/docs/guide-ru/db-migrations.md)