### Принцип работы urlManager
| Страница на сайта | Адрес страницы | Обработчик запроса | Маршрут (route)|
| ----------------- |:-------------:|:-------------:| -----:|
| Главная           | / |Метод actionIndex() в классе SiteController |site/index |
| О компании        | /about |Метод actionAbout() в классе SiteController |site/about |
| Все новости       | /news |Метод actionList() в классе NewsController   |news/list |

Роль urlManager - это найти подходящий маршрут согласно правилам  и передать работу в соответствующий обработчик. 
```php
# Прописываем маршруты
$rules = [
 '/'     => 'site/index',
 'about' => 'site/about'
 'news'  => 'news/list'
]; 
```