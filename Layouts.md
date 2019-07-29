Шаблоны - это часть представления, отвечающие за общие детали страницы. 

### Буферизация вывода 
```php
ob_start();
echo "Hello </br>"; 
echo "Hello </br>"; 
echo "Hello </br>"; 
echo "Hello </br>"; 
echo "Hello </br>"; 
echo "Hello </br>"; 
echo "Hello </br>"; 

$content = ob_get_contents();

ob_clean();

$content = strtr($content, 'o', 'O'); 

echo $content; 
```
### Метки
```php
PH_HEAD
PH_BODY_BEGIN
PH_BODY_END
```