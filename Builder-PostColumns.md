Класс-конструктор для добавления колонок в панель администратора на страницы типов записей и страниц.

***
### Типы колонок:
1. views - выводи кол-во просмотров. // Эта колонка должна быть первая в списке параметров
2. image - выводит изображение из произвольного поля
3. checkbox - выводит чекбокс из произвольного поля
4. text - выводит любое произвольное поле в виде текста
5. row_color - в зависимости от значения задает цвет строки на странице всех записей


### Пример использования:
````
new WPS_PostColumns(
  array(
    'post_type' => 'example_post_type',
    'fields'    => array(
      array(
        'field_type'   => 'views',
        'columns_name' => 'Просмотры'
      ),
      // views первый
      array(
        'field_type'   => 'image',
        'field_name'   => 'image',
        'columns_name' => 'image'
      ),
      array(
        'field_type'   => 'checkbox',
        'field_name'   => 'checkbox',
        'columns_name' => 'checkbox'
      ),
      array(
        'field_type'   => 'text',
        'field_name'   => 'input',
        'columns_name' => 'input',
        'after_text'   => ''
      ),
      array(
        'field_type'   => 'row_color',
        'field_name'   => 'checkbox',
        'columns_name' => 'Row Color',
        'options'      => array(
          "on" => "rgba(130, 218, 185, 0.3)",
          ""   => "rgba(255, 90, 90, 0.3)",
        )
      ),
    )
  )
);
````

* after_text - доп. параметр для добавления текста после поля "text"