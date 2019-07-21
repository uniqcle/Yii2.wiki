> Models реализует логику и работает с данными

Расширяемся от базового класса ```yii\base\Model```

### Attributes
Создаем ```frontend/models/Stuff.php```
```php
namespace frontend\models; 

//Подключаем базовый класс Model
use yii\base\Model; 

class Stuff extends Model 
{
	//Атрибуты - публичные св-ва
	public $firstName; 
	public $lastName; 
	public $middleName; 
	public $salary; 

}
```
Доступ к элементам объекта

Создаем ```frontend/controllers/StuffController.php```
```php
namespace frontend\controllers; 

use yii\web\Controller; 
use frontend\models\Stuff; 

class StuffController extends Controller
{

	public function actionIndex(){

		$stuff1 = new Stuff(); 

		$stuff1 -> firstName = 'Kirill'; 
		$stuff1 -> lastName = 'Anuchkin'; 
		$stuff1 -> middleName = 'Andreevich'; 
		$stuff1 -> salary = 120000; 

		//Если к единичному свойству
		echo $stuff1->firstName;  

		//1. Реализация интерфейса ArrayAccess.
		//Обеспечивает к объектам как к массиву. 
		echo $stuff1['firstName']; 
		echo $stuff1['lastName']; 
		echo $stuff1['middleName'];
		echo $stuff1['salary'];


		//2. Реализация интерфейса Traversable
		//Можно обходить с помощью чикла foreach
		foreach($stuff1 as $attribute => $value):
			echo "$attribute : $value";
		endforeach; 

		echo '<hr>'; 

		foreach($stuff1 as $value):
			echo $value;
		endforeach; 


		//3. Реализация интерфейса Arrayable
		//С помощью метода toArray() представление атрибутов stuff в ввиде массива
		$array = $stuff1->toArray(); 

		debug($array); 


		//4. Получить список всех атрибутов, обратившись к методу getAttributes()
		$attrArray1 = $stuff1->getAttributes(); 

		debug($attrArray1); 


		//5. Получить список всех аттрибутов из св-ва attributes
		$attrArray2 = $stuff1->attributes; 

		debug($attrArray2); 

		//6. Получить список все аттрибутов из метода attributes()
		$attrArray3 = $stuff1->attributes(); 

		debug($attrArray3); 
	}
}
```
### Upload data. Validation

Для защиты подделки запроса Bad Request (#400). Необходимо внести изменения в файл ```frontend/config/main.php```
```php
'components' => [
        'request' => [
            'csrfParam' => '_csrf-frontend',
            'enableCsrfValidation' => false, //Отключить Csrf валидацию
        ],
...
```