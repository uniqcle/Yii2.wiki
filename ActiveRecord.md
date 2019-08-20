* [Preparing Database](https://github.com/uniqcle/Yii2/wiki/ActiveRecord#preparing-database)
* [Simple work with ActiveRecord](https://github.com/uniqcle/Yii2/wiki/ActiveRecord#simple-work-with-activerecord)
* [Methods of ActiveRecord](https://github.com/uniqcle/Yii2/wiki/ActiveRecord#methods-of-activerecord)

### Preparing Database
#### Миграция 1. Создание таблиц
```php
use yii\db\Migration;

class m190819_083127_books_shop extends Migration
{

public function safeUp(){
        $this->createBooks(); 
        $this->createPublishers(); 
        $this->createAuthors();
        $this->createBooksToAuthors(); 

    }

    public function safeDown(){

        $this->dropTable('books');
        $this->dropTable('publishers'); 
        $this->dropTable('authors'); 
        $this->dropTable('books_to_authors'); 
    }



     //////////////////////////////////////////////////////////////////
    //BOOKS
    //////////////////////////////////////////////////////////////////
    public function createBooks(){

        //Создание таблицы
        $this->createTable('books', [
            'id' => $this->primaryKey(), 
            'title' => $this->string(256), 
            'publisher_id' => $this->integer(11)->notNull()
        ]);      
    }


     //////////////////////////////////////////////////////////////////
    //PUBLISHERS
    //////////////////////////////////////////////////////////////////
    public function createPublishers(){

        //Создание таблицы publishers
        $this->createTable('publishers', [
            'id' => $this->primaryKey(), 
            'name' => $this->string(11)
        ]);
    }


    //////////////////////////////////////////////////////////////////
    //AUTHORS
    //////////////////////////////////////////////////////////////////
    public function createAuthors(){

        $this->createTable('authors', [
            'id' => $this->primaryKey(), 
            'name' => $this->string(11)
        ]);
    }


     //////////////////////////////////////////////////////////////////
    //BOOKS_TO_AUTHORS
    //////////////////////////////////////////////////////////////////
    public function createBooksToAuthors(){

     $this->createTable('books_to_authors', [
        'books_id' => $this->integer(),
        'author_id' => $this->integer(),
        'created_at' => $this->dateTime(),
        'PRIMARY KEY(books_id, author_id)',
    ]);
   }

}
```
#### Миграция 2. Добавление ключей
```php
use yii\db\Migration;

class m190819_100700_foreign extends Migration
{

    public function safeUp()
    {
        //Добавление ключа к связывающей таблице books
        $this->addForeignKey(
             'fk-books-publishers',  //Название ограничения внешнего ключа.
             'books',                //Таблица, к которой будет добавлено ограничение внешнего ключа.
             'publisher_id',         //Имя столбца, к которому будет добавлено ограничение. Если столбцов несколько, разделите их запятыми или используйте массив.
             'publishers',           //Таблица, на которую ссылается внешний ключ.
             'id',                   // Имя столбца, на который ссылается внешний ключ. Если столбцов несколько, разделите их запятыми или используйте массив.
             'CASCADE',              // delete
             'CASCADE'               //update
         );

          $this->addForeignKey(
            'fk-books',            
            'books_to_authors',    
            'books_id',            
            'books',               
            'id',                  
            'RESTRICT',             
            'RESTRICT'              
        );

          $this->addForeignKey(
             'fk-authors', 
             'books_to_authors', 
             'author_id',
             'authors', 
             'id',
             'RESTRICT',
             'RESTRICT'
          ); 
    }

    public function safeDown()
    {
        
        $this->dropForeignKey('fk-books', 'books_to_authors'); 
        $this->dropForeignKey('fk-authors', 'books_to_authors'); 
        $this->dropForeignKey('fk-books-publishers', 'books');
    }
}
```
#### Миграция 3. Добавление данных
```php

use yii\db\Migration;

class m190820_040204_insert extends Migration
{
 
    public function safeUp()
    {
        //Добавление в publishers
        $this->insert('publishers', [
            'id' => 1,
            'name' => 'Эксмо'
        ]);

        $this->insert('publishers', [
            'id' => 2,
            'name' => 'Williams'
        ]);

         $this->insert('publishers', [
            'id' => 3,
            'name' => 'OReally'
        ]);

         $this->insert('publishers', [
            'id' => 4,
            'name' => 'Standard'
        ]);


        //Добавление в books
        $this->insert('books', [
            'id' => 1,
            'title' => 'Тестовая книга1', 
            'publisher_id' => 1
        ]);

        $this->insert('books', [
            'id' => 2,
            'title' => 'Тестовая книга2', 
            'publisher_id' => 3
        ]);

        $this->insert('books', [
            'id' => 3,
            'title' => 'Тестовая книга3', 
            'publisher_id' => 2
        ]);

        $this->insert('books', [
            'id' => 4,
            'title' => 'Тестовая книга4', 
            'publisher_id' => 3
        ]);

        $this->insert('books', [
            'id' => 5,
            'title' => 'Тестовая книга5', 
            'publisher_id' => 2
        ]);

        //Добавление в authors
        $this->insert('authors', [
            'id' => 1,
            'name' => 'Автор 1' 
        ]);

        $this->insert('authors', [
            'id' => 2,
            'name' => 'Автор 2' 
        ]);

        $this->insert('authors', [
            'id' => 3,
            'name' => 'Автор 3' 
        ]);

        $this->insert('authors', [
            'id' => 4,
            'name' => 'Автор 4' 
        ]);

        //Добавление в books_to_authors
        $this->insert('books_to_authors', [
            'books_id' => 1,
             'author_id' => 2,
            'created_at' => '2019-08-19 13:45' 
        ]);

        $this->insert('books_to_authors', [
            'books_id' => 2,
            'author_id' => 3,
            'created_at' => '2019-08-20 13:45'  
        ]);

        $this->insert('books_to_authors', [
            'books_id' => 3,
            'author_id' => 1,
            'created_at' => '2019-08-21 13:45' 
        ]);

        $this->insert('books_to_authors', [
            'books_id' => 4,
            'author_id' => 4,
            'created_at' => '2019-08-22 13:45' 
        ]);
    }

 
    public function safeDown()
    {
       
       $this->delete('books', ['in', 'id', [
           1, 2, 3, 4, 5, 6, 7, 8, 9, 10
       ]]);

       $this->delete('publishers', ['in', 'id', [
           1, 2, 3, 4, 5, 6, 7, 8, 9, 10
       ]]);

       $this->delete('books_to_authors', ['in', 'id', [
           1, 2, 3, 4, 5, 6, 7, 8, 9, 10
       ]]);

       $this->delete('authors', ['in', 'id', [
           1, 2, 3, 4, 5, 6, 7, 8, 9, 10
       ]]);
    }

}
```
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
### Methods of ActiveRecord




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