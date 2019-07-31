### HTML
Используется для формирования тегов. 

 ``` Html::a('', []); ```
```php
...
use yii\helpers\Html;
...
<li role="presentation"><?php echo Html::a('Статья', ['site/index']); ?> </li>
...
```