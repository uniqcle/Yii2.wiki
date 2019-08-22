* [Preparing Database. Migrations](https://github.com/uniqcle/Yii2/wiki/ActiveRecord#preparing-database)
* [Simple work with ActiveRecord](https://github.com/uniqcle/Yii2/wiki/ActiveRecord#simple-work-with-activerecord)
* Getting Data


### Simple work with ActiveRecord
```frontend\controllers\BookshopController.php```
```php
namespace frontend\controllers;

use frontend\models\Book; 

class BookshopController extends \yii\web\Controller
{
    public function actionIndex()
    {   
    	$model = new Book(); 

    	$model->title = 'Test book'; 
    	$model->publisher_id = 2;

    	$model->save();

        return $this->render('index');
    }

}
```
```frontend\models\Book.php```
```php
namespace frontend\models; 

use yii\db\ActiveRecord; 

class Book extends ActiveRecord 
{
	//Указываем классу Book с какой таблицей он должен работать
	public static function tableName(){
		return '{{books}}'; //Возвращает имя таблицы, с кот. будет работать данный класс
	}

	public function rules(){

		return [
			[['title'], 'required']
		]; 
	}
}
```





* [Документация](https://github.com/yiisoft/yii2/blob/master/docs/guide-ru/db-active-record.md)
* [Документация](https://yiiframework.com.ua/ru/doc/guide/2/db-active-record/)
```php
/*
find
findOne 
findAll
findBySql
	select 
		where 
		andwhere 
		orwhere 
		orderBy
			all
			one 
	save 
	insert 
	delete 
*/
//В контроллере 
public function actionActiverecord(){
$model = User::find()->all(); //Получаем все записи из таблицы User 

$model = User::find()->select('id')->all(); //Выбрать только id
$model = User::find()->select(['id', 'name', 'age'])->all(); //Выбрать id, name, age
$model = User::find()->select(['id', 'name', 'age'])->where(['id' => 1])->all(); //Выбрать id, name, age, где id = 1
$model = User::find()->select(['id', 'name', 'age'])->where(['id' => 1])->orWhere(['age' => 30])->all();
$model = User::find()->select(['id', 'name', 'age'])->where(['id' => 1, 'name' => 'Ivan'])->all();
$model = User::find()->select(['id', 'name', 'age'])->where(['id' => 1])->andWhere(['name' => 'Ivan'])->all(); //или так

$model = User::find()->select(['id', 'name', 'age'])->orderBy(['id' => SORT_DESC])->all(); // ->one() если 1 запись нужно вывести

$model = User::findOne(1); //Если нужно быстро извлечь 1 запись c id = 1

$model = User::findBySql('SELECT * FROM `user`')->all(); 

//Вставка Save()
$user = new User; 
$user->name = 'Andrey'; 
$user->email = 'email@email'; 
$user->age = '35'; 

if( $user->save() ){  //insert() добавляет новые значения, а save() может апдейтить данные 
	echo 'success'; 
}

//Удаление delete()
$user->User::findOne(10); 
$user->delete();

$user->User::find()->where(['id' => 11])->one();
$user->delete();

return $this->render('activerecord', [
	'model' => $model
]);
}


//Во View 
foreach($model as $user):
	$user->id; 
	$user->name; 
	$user->surname; 
endforeach; 
```
#### Работа со связными данными #### 
Для работы со связными данными посредством Active Record вы прежде всего должны объявить связи в классе Active Record. Эта задача решается простым объявлением методов получения связных данных для каждой интересующей вас связи как показано ниже:
```php
class Customer extends ActiveRecord
{
    public function getOrders()
    {
        return $this->hasMany(Order::className(), ['customer_id' => 'id']);
    }
}

class Order extends ActiveRecord
{
    public function getCustomer()
    {
        return $this->hasOne(Customer::className(), ['id' => 'customer_id']);
    }
}
```
Покупатель может иметь много заказов в то время, как заказ может быть сделан лишь одним покупателем.
#### Доступ к связным данным ####
После объявления связей вы можете получать доступ к связным данным с помощью имён связей. Это происходит таким же образом, каким осуществляется доступ к свойству объекта объявленному с помощью метода получения связных данных. 
```php
// SELECT * FROM `customer` WHERE `id` = 123
$customer = Customer::findOne(123);

// SELECT * FROM `order` WHERE `customer_id` = 123
// $orders - это массив объектов Order
$orders = $customer->orders;
```
```php
$customer->orders; // массив объектов `Order`
$customer->getOrders(); // объект ActiveQuery
```