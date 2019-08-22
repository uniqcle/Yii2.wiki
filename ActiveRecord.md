* Getting Data
* Inserting Data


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
