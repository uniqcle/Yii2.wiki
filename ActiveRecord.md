* Getting Data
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
```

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
