Во вью добавляем ActiveForm ``` frontend/views/employee/register.php ```
```php
use yii\widgets\ActiveForm;
use yii\helpers\Html;

//Если есть ошибки
if( $model->hasErrors() ){

//Если валидация не прошла. В модель записываются ошибки валидации
//Эти ошибки можно вызвать методом getErrors() это массив
$errors = $model->getErrors(); 

foreach($errors as $error):
  foreach($error as $item):
    echo $item.'</br>'; 
  endforeach; 
endforeach; 

}

?>

<h3>Register employee</h3>

<?php $form = ActiveForm::begin(); ?>

    <?php echo $form->field($model, 'firstName'); ?>

    <?php echo $form->field($model, 'lastName'); ?>

    <?php echo $form->field($model, 'middleName'); ?>

<?php echo $form->field($model, 'email'); ?>

<?php echo $form->field($model, 'salary'); ?>

<?php echo $form->field($model, 'bday'); ?>

<?php echo $form->field($model, 'startday'); ?>

<?php echo $form->field($model, 'position'); ?>

<?php echo $form->field($model, 'city')->dropDownList([
        '1' => 'Novosibirsk',
        '2' => 'Barnaul',
        '3' => 'Omsk'
]); ?>

<?php echo $form->field($model, 'idcode'); ?>

    <?php echo Html::submitButton('Отправить', ['class' => 'btn btn-primary']); ?>

<?php ActiveForm::end(); ?>
```
В контроллере ``` frontend/controllers/EmployeeController.php ``` загружаем данные в модель 
```php
namespace frontend\controllers; 

use Yii; 
use yii\web\Controller; 
use frontend\models\Employee; 

class EmployeeController extends Controller 
{
	// Регистрация сотрудника
	public function actionRegister(){

		$model = new Employee(); 

		$model->scenario = Employee::SCENARIO_EMPLOYEE_REGISTER; 

		$formData = Yii::$app->request->post();

		
		if( Yii::$app->request->isPost ){

		//Безопасное массовое присваивание. Согласно сценариям
        //1. Вариант
		//$model->attributes = $formData['Employee'];

        //2. Вариант
        $model->load( $formData );

			if( $model->validate() && $model->register() ){

				Yii::$app->session->setFlash('success', 'Вы успешно зарегестрированы');				

			}  
		}

		return $this->render('register', [
			'model' => $model
		]);
	}
}
```
По модели проходит валидация ``` frontend/models/Employee.php ```
```php
namespace frontend\models; 

use Yii; 
use yii\base\Model; 

class Employee extends Model 
{	
	//Имя сценариев - их лучше поместить в константы
	const SCENARIO_EMPLOYEE_REGISTER = 'employee_register'; 
	const SCENARIO_EMPLOYEE_UPDATE =   'employee_update'; 

	public $firstName; 
	public $lastName; 
	public $middleName; 
	public $salary; 
	public $email; 
	public $bday; 
	public $startday; 
	public $city; 
	public $position; 
	public $idcode; 

	//Возвращает массив, в котором перечислены сценарии и атрибуты, которые в них используются
	public function scenarios(){

		return [
			self::SCENARIO_EMPLOYEE_REGISTER => ['firstName', 'lastName', 'middleName', 'salary', 'email', 'bday', 'startday', 'city', 'position', 'idcode'], 
			self::SCENARIO_EMPLOYEE_UPDATE => ['firstName', 'lastName', 'middleName', 'salary']
		]; 
	}

	public function rules(){

		return [
			[['email'], 'email'], 
			[['firstName', 'lastName', 'salary', 'email', 'startday', 'position', 'idcode'], 'required'],
			['firstName', 'string', 'min' => 2], 
			[['lastName', 'middleName'], 'string', 'min' => 3], 
			[['salary'], 'number', 'min' => 20000, 'max' => 100000], 
			[['bday', 'startday'], 'date', 'format' => 'php:Y-m-d'],
			['middleName', 'required', 'on' => self::SCENARIO_EMPLOYEE_UPDATE]
		]; 
	}

	public function register(){

		$sql = "INSERT INTO employee (id, firstName, lastName, middleName, salary, email, bday, startday, city, position, idcode ) VALUES (null, '{$this->firstName}', '{$this->lastName}', '{$this->middleName}', '{$this->salary}', '{$this->email}', '{$this->bday}', '{$this->startday}', '{$this->city}', '{$this->position}', '{$this->idcode}'); ";

		return Yii::$app->db->createCommand($sql)->execute(); 
	}

	public function update(){

		return true; 
	}

	public function maxSalary($countEmployees){

		$sql = "SELECT * FROM yii2advanced.employee ORDER BY salary DESC LIMIT $countEmployees; "; 

		return Yii::$app->db->createCommand( $sql )->queryAll();
	}
}
```