``` https://github.com/yiisoft/yii2-faker ```
### Installation
При установленном Composer в папке проекта запускаем

``` composer require --prefer-dist yiisoft/yii2-faker ```

### Usage
#### # 1 Insert Rows In DB
Если небольшое количество строк
```php
namespace frontend\controllers; 

use yii\base\Controller; 
use Faker\Factory; 
use frontend\models\News; 

class FakeController extends Controller 
{
	public function actionGenerate(){

		for($i = 0; $i < 10; $i++){
 	
			$faker = Factory::create();

			$newsItem = new News(); 

			$newsItem->title = $faker->text(35);

 			$newsItem->content =  $faker->text( rand(1000, 2000) );

 			$newsItem->status = rand(0, 1);

 			$newsItem->save();
 		}
 
	}
}
```