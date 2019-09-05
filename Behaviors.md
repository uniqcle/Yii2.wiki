### Not optimal
```php
namespace frontend\controllers\lib;

use Yii; 
use frontend\models\lib\Author; 

class AuthorController extends \yii\web\Controller
{
    
    //ПРОСМОТР
    public function actionIndex()
    {
        //1. СПОСОБ
        //Проверка доступа к экшену
        if( Yii::$app->user->isGuest ){
            return $this->redirect(['user/login']); 
        }

        $authors = Author::find()->all(); 
        return $this->render('index', [
            'authors' => $authors
        ]);
    }


    //СОЗДАНИЕ НОВОГО АВТОРА
    public function actionCreate()
    {
        //2. СПОСОБ
        $this->checkAccess(); 

        $author = new Author(); 
        $formData = Yii::$app->request->post(); 
        if( $author->load($formData) && $author->save() ){
            Yii::$app->session->setFlash('success', 'Новый автор добавлен'); 
            return $this->refresh();
        }
        return $this->render('create', [
            'author' => $author
        ]);
    }

    //РЕДАКТИРОВАНИЕ
    public function actionUpdate($id)
    {
        $author = Author::findOne($id); 
        $formData = Yii::$app->request->post(); 
        if( $author->load($formData) && $author->save() ){
            Yii::$app->session->setFlash('success', 'Данные автора обновлены'); 
            return $this->redirect(['lib/author/index']);
        }
        return $this->render('update', [
            'author' => $author
        ]);
    }


    //УДАЛЕНИЕ
    public function actionDelete($id)
    {
        $author = Author::findOne($id); 
        $author->delete(); 
        Yii::$app->session->setFlash('danger', 'Данная запись удалена!');
        return $this->redirect(['lib/author/index']);
    }

    //Метод проверки доступа
    public function checkAccess(){
        if( Yii::$app->user->isGuest ){
            return $this->redirect(['user/login']);  
        }
    }
}
```

**Поведение**
1. Описать класс поведения
2. Подключить поведение к компоненту

Создаем папку ```behaviors``` в папке ```frontend/controllers```. Эти поведения будут относиться к контроллерам. 