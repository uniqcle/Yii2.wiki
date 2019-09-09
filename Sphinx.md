Sphinx решает проблемы производительности
* Installing & Configuring Server
* Configuring Yii2
* Developing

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