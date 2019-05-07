#### Вспомогательные пакеты
```php
sudo apt update
sudo apt full-upgrade
sudo apt install build-essential tcl 
```
#### Качаем и распаковываем
```php
cd project                                            # Идем в папку с проектом
curl -O http://download.redis.io/redis-stable.tar.gz  # Качаем редис
tar xzvf redis-stable.tar.gz                          # Распаковываем
cd redis-stable                                       # Переходим в папку redis-stable
```
#### Компилируем и устанавливаем
```php
make              # Компилируем редис
make test         # Как скомпилируется, начинаем тестировать загруженный код командой
sudo make install #Если тестирование завершено успешно, то выполним установку командой
```
#### Настройка Redis
```php 
# Теперь пришло время настроить Редис, для начала создадим директорию, в которой будет хранится конфигурация. 
# Пусть это будет директория /etc/redis 
sudo mkdir /etc/redis 
# Теперь скопируем файл-образец конфигурации Redis из скаченного нами ранее архива Redis
cp redis.conf /etc/redis   
sudo nano /etc/redis/redis.conf #изменим там несколько моментов
``` 
``` supervised no ---> supervised systemd ```

``` dir ./  ---> dir /var/lib/redis ```

В этом файле находим опцию ``` supervised ```. По умолчанию она выставлена в no.

Так как мы используем ОС (убунту), где все службы запускаются службой systemd (link is external),  то изменим значение  данной опции на systemd -- чтобы наш файл /etc/redis/redis.conf выглядел как-то так

```php
. . .......
# If you run Redis from upstart or systemd, Redis can interact with your
# supervision tree. Options:
#   supervised no      - no supervision interaction
#   supervised upstart - signal upstart by putting Redis into SIGSTOP mode
#   supervised systemd - signal systemd by writing READY=1 to $NOTIFY_SOCKET
#   supervised auto    - detect upstart or systemd method based on
#                        UPSTART_JOB or NOTIFY_SOCKET environment variables
# Note: these supervision methods only signal "process is ready."
#       They do not enable continuous liveness pings back to your supervisor.
supervised systemd
```
Далее находим опцию ``` dir ``` в том же файле (опция показывает редису, где хранить свои постоянные данные).  Нужно какое-нибудь место, где Редис имеет права на запись, а обычные пользователи не могут просматривать -- будем использовать директорию для этого директорию ``` /var/lib/redis ``` (создазим её чуть позже, а пока просто измените значение опции в файле) - то есть должно стать как-то так:
 
```php
...
# The working directory.
#
# The DB will be written inside this directory, with the filename specified
# above using the 'dbfilename' configuration directive.
#
# The Append Only File will also be created inside this directory.
#
# Note that you must specify a directory here, not a file name.
dir /var/lib/redis
...
```
Также можно раскомментировать опцию 
``` maxmemory 128 mb ```
#### Создаём для Redis файл модуля (systemd) ####
Далее создадим конфигурационный файл, с помощью которого система сможет руководить процессом Redis.
Создадим и откроем файл:

``` sudo nano /etc/systemd/system/redis.service ```

-- где мы начнём описания особенностей функционирования редис-а секцией [Unit], в которой укажем, что необходимо наличие работы "с сетью" перед тем, как появится смысл запускать наш процесс:
```
[Unit]
Description=Redis In-Memory Data Store
After=network.target
```
В секции [Service] нам необходимо описать поведение службы. Из соображений безопасности мы не будем запускать наш сервис из-под root. Создадим отдельных пользователя и группу, которых для ясности назовём "redis". Пользователей и группу создадим чуть позже, а пока продолжим заполнять секцию

Чтобы сервис (служба) стартовал, нам достаточно запустить бинарник редиса, но который указывают настройки.
А чтобы остановить редис, мы можем использовать команду:

``` shutdown ```

которая может быть выполнена бинарником redis-cli.

Также так как мы хотим, чтобы редис по возможности поднимался после падений, то выставим опцию Restart в "always" после чего наш файл ``` /etc/systemd/system/redis.service ``` будет выглядеть так:

```
[Unit]
Description=Redis In-Memory Data Store
After=network.target
 
[Service]
User=redis
Group=redis
ExecStart=/usr/local/bin/redis-server /etc/redis/redis.conf
ExecStop=/usr/local/bin/redis-cli shutdown
Restart=always
```
Ну и наконец в секции [Install] , мы можем определить the цель для systemd (systemd target) которая позволит загрузить нашу службу при старте системы (автозагрузка) -- т.е. теперь наш файл (/etc/systemd/system/redis.service) выглядит так:
```
[Unit]
Description=Redis In-Memory Data Store
After=network.target

[Service]
User=redis
Group=redis
ExecStart=/usr/local/bin/redis-server /etc/redis/redis.conf
ExecStop=/usr/local/bin/redis-cli shutdown
Restart=always

[Install]
WantedBy=multi-user.target
```
