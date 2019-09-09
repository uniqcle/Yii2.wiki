Sphinx решает проблемы производительности
* [Installing & Configuring Server](https://github.com/uniqcle/Yii2/wiki/Sphinx#installing--configuring-server)
* [Configuring Yii2](https://github.com/uniqcle/Yii2/wiki/Sphinx#configuring-yii2)
* [Developing](https://github.com/uniqcle/Yii2/wiki/Sphinx#developing)

### Installing & Configuring Server

```php
sudo add-apt-repository ppa:builds/sphinxsearch-rel22  //Добавляем репозиторий
sudo apt-get update                                    //Выполняем обновление
sudo apt-get install sphinxsearch                      //Установка
sudo service sphinxsearch start                        //Запускаем процесс
```
Она запускает индексы, но для того, чтобы сфинкс знал какие индексы создавать необходимо сконфигурировать

* Открываем папку ```/etc/sphinxsearch``` в ней ```sphinx.conf```
* Сохраняем старый под другим именем ```mv sphinx.conf sphinx_old.conf```
* Создаем новый ```nano sphinx.conf```
```
source news_content
{
  type          = mysql
  sql_host      = localhost
  sql_user      = yii2user
  sql_pass      = 111111
  sql_db        = yii2advanced
  sql_port      = 3306
  sql_query     = \
  SELECT id, content \
  FROM news
  #sql_query     = \
  #SELECT id, content, status, content as content_attribute \
  #FROM news
  #sql_attr_uint = status
  #sql_attr_string = content_attribute
}
index idx_news_content
{
  source            = news_content
  path              = /var/lib/sphinxsearch/data/test1
  docinfo           = extern
  charset_type      = sbcs
}
searchd
{
  listen            = localhost:9306:mysql41
  log               = /var/log/sphinxsearch/searchd.log
  query_log         = /var/log/sphinxsearch/query.log
  read_timeout      = 5
  max_children      = 30
  pid_file          = /var/run/sphinxsearch/searchd.pid
  max_matches       = 1000
  seamless_rotate   = 1
  preopen_indexes   = 1
  unlink_old        = 1
  binlog_path       = /var/lib/sphinxsearch/data
}
```
* Останавливаем процесс Sphinx перед процедурой создания индекса 

```sudo service sphinxsearch stop```
* Запускаем индекс 

```sudo indexer --all```
> Возможно будут возникать Warnings, лучше обновиться до 3-й версии Sphinx'a

* Запускаем процесс 

```sudo service sphinxsearch start ```

### Configuring Yii2
```https://github.com/yiisoft/yii2-sphinx```

1. Устанавливаем

В папке с проектом запускаем ```composer require --prefer-dist yiisoft/yii2-sphinx```

2. Настраиваем

Подключаем проект к программе Sphinx

```frontend/config/main-local.php```
```php
'components' => [
     'sphinx' => [
        'class' => 'yii\sphinx\Connection',
        'dsn' => 'mysql:host=127.0.0.1;port=9306;dbname=yii2advanced',
        'username' => 'yii2user',
        'password' => '111111',
    ],
    ...
],
```
### Developing
