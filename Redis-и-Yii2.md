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