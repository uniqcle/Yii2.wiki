### Validators Crib
```php
['categories', 'each', 'rule' => ['integer']],
[['placeId'], 'required'],
[['id'], 'integer'],
[['description'], 'string'],
[['rating'], 'in', 'range' => [1, 2, 3]],
[['someDate'], 'date', 'format' => 'php:Y-m-d'],
[['somePattern'], 'match', 'pattern' => '/^[a-zA-Z0-9_-]+$/'],
['endTime', 'compare',
                'compareAttribute' => 'startTime',
                'operator' => '>',
                'message' => Yii::t('validation', 'endtime must be greater than starttime'),
],
[['siteAddress'], 'url'],
[['link'], 'url', 'defaultScheme' => 'http'],  // Validates URL. Prepend scheme if neede
```
### Custom Validation Function
Собственные валидаторы ничего не должны возвращать. Единственное в случае ошибки - вызывать метод addError() в случае ошибки. 
```php
...
    public function rules(){

        return [
            ['name', 'required'],
            ['email', 'myRule']
        ];
    }

    public function myRule($attr){
        if(!in_array($this->$attr, ['uniqcle@yandex.ru', 'it@sibagrotrade.com'])){
            $this->addError($attr, 'Неправильная почта');
        }
    }
...
```

 * [Core Validators](https://yiiframework.com.ua/ru/doc/guide/2/tutorial-core-validators/)
