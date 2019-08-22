* Getting Data
* Example Getting Data
* Inserting Data


### Getting Data
ActiveQuery object - Запрос к БД. Объект ActiveQuery собирает всю информацию, которую нужно выполнить. 
```php
# Создать объект запроса к БД. Вернет объект класса ActiveQuery
$query = Book::find(); 
```
#### 1) Методы модификации запроса
```php
# Каждый метод для модификации запроса изменяет внутреннее состояние query, 
# поэтому query будет знать что ему делать
$query->where(['id' => 1]);
$query->orderBy('id');         
$query->limit(2);              //У объекта query вызываем метод limit
```
#### 2) Методы получения данных
```php
$books = $query->all();
```
#### Итог
На выходе получаем массив объектов класса books (атрибуты и методы), а в DAO массив. 
```php
return $this->render('index', compact('books') );
```
Примеры:
```php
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
```

### Example Getting Data
В ```frontend/controllers/shop/ProductController.php```
```php
namespace frontend\controllers\shop; 

use yii\web\Controller;
use frontend\models\shop\Product; 

class ProductController extends Controller 
{
	public function actionIndex(){
                //Создать объект запроса к БД. Вернет объект класса ActiveQuery
		$query = Product::find();
              
		$brand = 1; 

		$query->where(['brand' => $brand]);
		$query->limit(2);                     //У объекта query вызываем метод limit

		$products = $query->all(); 

		//или так. Используя шаблон проектирования "Текучий интерфейс"
		//$products = Product::find()->where(['brand' => $brand])->limit(2)->all(); 

		return $this->render('index', compact('products') );
	}
}
```
В ```frontend/models/shop/Product.php```
```php
namespace frontend\models\shop; 

use Yii; 
use yii\db\ActiveRecord; 

class Product extends ActiveRecord 
{

	//Изменяем БД на db2
	public static function getDb(){
		return Yii::$app->db2; 
	}

	//Возвращает название таблицы с которой работаем
	public static function tableName(){
		return '{{products}}'; 
	}

	//Правила валидации
	public function rules(){

		return [
			[['date_buy'], 'required']
		]; 
	}

	//Метод для получения даты в модели
	public function getDateBuy(){
		//Если дата задана - вернем эту дату. Если нет - вернем строку Not Set
		// Дату предварительно форматируем компонентом Yii::$app->formatter->asDatetime()
		return ($this->date_buy) ? Yii::$app->formatter->asDatetime($this->date_buy, 'short') : 'Not Set' ; 
	}

	//СВЯЗЬ ОДИН К ОДНОМУ
	//Получаем объект связанные brands
	public function getBrand(){
		// hasOne() Получаем связь с брендами
		// Параметры: название класса и колонки, кот. связаны, где
		// id в таблице brands
		// brand в таблице products
		// Метод hasOne() вернет ActiveQuery, в кот. запрос уже готов. 
		// Останется только получить данные one()
		return $this->hasOne(Brand::className(), ['id' => 'brand'])->one();

	}


	public function getBrandName(){

		$brand = $this->getBrand() ; 

		if($brand){
			return  $brand->title; 
		} 
		return 'Not set'; 
	}

	//СВЯЗЬ МНОГОЕ КО МНОГИМ
	/*
	1. Создадим связь Products hasMany() ProductsOrders.  СВЯЗЬ ОДИН КО МНОГИМ
	2. Создадим ActiveRecord для Orders
	3. Создадим связь Products hasMany() Orders ч/з промежуточную табл. ProductsOrders 
	*/
	// Имея ID продукта мы можем найти заказы, связанные с этим продуктом через таблицу products_orders
	//Получим связи products
	public function getProductsToOrders(){

		return $this->hasMany(ProductsOrders::className(), ['product_id' => 'id']);
	}


	public function getOrders(){

		return $this->hasMany(Order::className(), ['id' => 'order_id'] )->via('productsToOrders')->all();  //без get с маленькой буквы
	}

}
```
В ```frontend/models/shop/ProductsOrders.php```
```php
namespace frontend\models\shop;

use Yii;

/**
 * This is the model class for table "products_orders".
 *
 * @property int $product_id
 * @property int $order_id
 * @property int $count
 */
class ProductsOrders extends \yii\db\ActiveRecord
{
    /**
     * {@inheritdoc}
     */
    public static function tableName()
    {
        return 'products_orders';
    }

    /**
     * @return \yii\db\Connection the database connection used by this AR class.
     */
    public static function getDb()
    {
        return Yii::$app->get('db2');
    }

}
```
В ```frontend/models/shop/Brand.php```
```php
namespace frontend\models\shop;

use Yii;

/**
 * This is the model class for table "brands".
 *
 * @property int $id
 * @property string $title
 */
class Brand extends \yii\db\ActiveRecord
{
    /**
     * {@inheritdoc}
     */
    public static function tableName()
    {
        return 'brands';
    }

    /**
     * @return \yii\db\Connection the database connection used by this AR class.
     */
    public static function getDb()
    {
        return Yii::$app->get('db2');
    }

    /**
     * {@inheritdoc}
     */
    public function rules()
    {
        return [
            [['title'], 'required'],
            [['title'], 'string', 'max' => 45],
        ];
    }

    /**
     * {@inheritdoc}
     */
    public function attributeLabels()
    {
        return [
            'id' => 'ID',
            'title' => 'Title',
        ];
    }
}
```
В ```frontend/views/shop/product/index.php```
```php
Продукты: 
<?php foreach($products as $product): ?>

<h3>Продукт <?php echo $product->id; ?> </h3>

<p> <?=$product->price; ?></p>
<p> <?=$product->getDateBuy(); ?> </p>

<p><?php echo $product->getBrandName(); ?>

<h5>Кто заказал этот товар</h5>

<?php $orders = $product->getOrders(); ?>
<?php foreach($orders as $order): ?>	

	<p><?=$order->name.' '.$order->phone; ?></p>
 
<?php endforeach; ?>
 

</p>
<hr>

<?php endforeach; ?>
```