Доступные типы UI элементов:
1. [UI_Input](#ui_input)
2. [UI_Textarea](#ui_textarea)
3. [UI_Checkbox](#ui_checkbox)
4. [UI_WP_editor](#ui_wp_editor)
5. [UI_Select](#ui_select)
6. [UI_Image](#ui_image)
7. [UI_SimpleGallery](#ui_simplegallery)
8. [UI_Repeater](#ui_repeater)
9. [UI_Message](#ui_message)
10. [UI_File](#ui_file)
11. [UI_Button](#ui_button)
12. [UI_Map](#ui_map)
13. [UI_HTML](#ui_html)


***

Стандартный массив параметров для большинства полей выглядит так:

````
array(
  'field_type'   => 'type_UI_element',
  'field_name'   => 'unique_ID',
  'title'        => 'field_title',
  'description'  => 'field_description',
),
````

Но для работы некоторых требуются дополнительные параметры.

***


## UI_Input
Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать первые три параметра. Остальное опционально.

Настройки по умолчанию:

````
array(
  'field_type'   => 'input',
  'field_name'   => 'input',
  'title'        => 'input text',
  'description'  => '',
  'type_input'   => 'text',
  'def_value'    => '',
  'placeholder'  => '',
  'required'     => false,
  'autocomplete' => 'off',
  'class'        => 'wps_ui_input',
  'add_class'    => ''
),
````
- ********field_type******** - тип UI элемента (обязательно)
- ********field_name******** - id мета-поля (обязательно)
- ********title******** - заголовок
- ********description******** - доп. описание поля
- ********type_input******** - тип поля input ( text, number, email, password, color, date )
- ********def_value******** - значение по умолчанию (если поле пустое)
- ********placeholder******** - placeholder поля input
- ********required******** - установить обязательным полем
- ********autocomplete******** - включить autocomplete
- ********class******** - переписывает класс по умолчанию
- ********add_class******** - добавляет класс


## UI_Textarea

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать первые три параметра. Остальное опционально.

Настройки по умолчанию:
````
array(
  'field_type'   => 'textarea',
  'field_name'   => 'textarea',
  'title'        => 'textarea',
  'description'  => '',
  'def_value'    => '',
  'placeholder'  => '',
  'height'       => '100',
  'class'        => 'wps_ui_textarea',
  'add_class'    => '',
  'editor'       => false // подключить визуальный редактор
),
````
- **height** - высота поля [px]
- **editor** - подключает визуальный редактор


## UI_Checkbox

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать первые три параметра. Остальное опционально.

Настройки по умолчанию:
````
array(
  'field_type'   => 'checkbox',
  'field_name'   => 'checkbox',
  'title'        => 'checkbox',
  'description'  => '',
  'class'        => 'wps_ui_checkbox_css',
),
````
Возвращает "on", если включен и ничего, если выключен.


## UI_WP_editor

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать первые три параметра. Остальное опционально.

Настройки по умолчанию:
````
array(
  'field_type'   => 'wp_editor',
  'field_name'   => 'wp_editor',
  'title'        => 'wp_editor',
  'description'  => '',
  'def_value'    => '',
  'options'      => array(),
),
````

- **options** - массив с настройками редактора


Настройки редактора по умолчанию:
````
'options' => array(
  'wpautop'       => 0, // wpautop() добавляет параграфы
  'textarea_rows' => 5,
  'media_buttons' => 0,
  'teeny'         => 0,
  'dfw'           => 1,
  'tinymce' => array(
    //'toolbar2'         => '',
    'resize'           => false, 
    'wp_autoresize_on' => true
  ),
  'quicktags'        => 1,
  'drag_drop_upload' => false,
);
````



## UI_Select

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать три параметра и массив 'options'. Остальное опционально.

Настройки по умолчанию:
````
array(
  'field_type'  => 'select',
  'field_name'  => 'select',
  'title'       => 'UI_Select',
  'description' => 'select desc',
  'def_value'   => array("key"),
  'multiple'    => false,
  'add_class'   => 'fn_select2',
  'options'     => array(
    'key'  => 'val',
    'key1' => 'val1',
    'key2' => 'val2',
  )
),
````
- **multiple** - подключает мультивыбор
- **options** - массив <option value="key">val</option> (обязательно)  

Для более удобной работы с мультиселектом есть два скрипта: "multijs" и "select2".
Для их подключения необходимо указать в параметре "add_class" один из двух классов: "fn_multijs" или "fn_select2".


## UI_Image

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать первые три параметра. Остальное опционально.

Настройки по умолчанию:
````
array(
  'field_type'   => 'image', 
  'field_name'   => 'image',
  'title'        => 'image title',
  'description'  => '',
),
````


## UI_SimpleGallery

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать первые три параметра. Остальное опционально.

Работает c "Drag-and-drop".

Настройки по умолчанию:
````
array(
  'field_type'   => 'simple_gallery', 
  'field_name'   => 'simple_gallery',
  'title'        => 'simple_gallery title',
  'description'  => '',
),
````

Для вывода используется метод класса "wps__get_simple_gallery()", который возвращает массив с идентификаторами изображений:

````
$gallery = UI_SimpleGallery::wps__get_simple_gallery( 'simple_gallery' );
````


## UI_Repeater

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Позволяет создавать конструкции блоков.

Доступные поля: 
- UI_Input
- UI_Textarea
- UI_Checkbox
- UI_Image
- UI_SimpleGallery
- UI_File
- UI_Select

Работает c "Drag-and-drop".

Необходимо указать первые три параметра и массив полей. Остальное опционально.

Настройки по умолчанию:
````
array(
  'field_type'   => 'repeater', 
  'field_name'   => 'repeater',
  'title'        => 'repeater text',
  'description'  => '',
  'width'        => '',
  'fields'       => array()
),
````

Например:

````
array(
  'field_type'  => 'repeater',
  'field_name'  => 'repeater',
  'title'       => 'repeater title',
  'description' => 'repeater desc',
  'fields'      => array(
    // поля 
    array(
      'field_type'  => 'image',
      'field_name'  => 'image',
      'title'       => 'image title',
      'description' => 'image desc',
    ),
    array(
      'field_type'  => 'input',
      'field_name'  => 'input1',
      'title'       => 'input title',
      'description' => 'input desc',
    ),
    array(
      'field_type'  => 'textarea',
      'field_name'  => 'textarea1',
      'title'       => 'textarea title',
      'description' => 'textarea desc',
    ),
    
  )
),
````

- **width** - ширина динамического блока. Значение с размерностью ( 100px )
- **fields** - массив с параметрами полей

Для вывода используется метод класса "wps__get_repeater()", который возвращает массив с данными:

````
$repeater = UI_Repeater::wps__get_repeater( 'repeater' );
````


## UI_Message

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать первый параметр. Остальное опционально.

Настройки по умолчанию:
````
array(
  'field_type'   => 'message',
  'type_message' => 'info', 
  'message'      => '',
),
````
- **type_message** - тип сообщения (info, warning)


## UI_File

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать первые три параметра. Остальное опционально.

Настройки по умолчанию:
````
array(
  'field_type'   => 'file', 
  'field_name'   => 'file',
  'title'        => 'file text',
  'description'  => 'file description',
  'def_value'    => '',
),
````


## UI_Button

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage.

Для чего: чтобы создавать кнопки в админской части сайта, к которой подключаем свои обработчики.
Так же есть готовый обработчик для ajax событий, подходит если нет необходимости передавать дополнительные данные скрипту.

Настройки по умолчанию:
````
array(
  'field_type'  => 'button',
  'btn_value'   => 'Кнопка',
  'class'       => '',
  'id'          => '',
  'title'       => 'button title',
  'description' => 'button desc',
  'confirm'     => '',
  // if need ajax
  'ajax'        => false,
  'ajax_action' => '', // name wp ajax action hook
  'set_timeout' => ''  // js setTimeout before alert block clear
),
````

Вариант 1. Когда нам не нужен ajax или есть необходимость писать свой обработчик.

Подключаем:
````
array(
  'field_type'  => 'button',
  'btn_value'   => 'Чудо Кнопка',
  'class'       => 'my_button_class',
  'id'          => 'my_button_id',
  'title'       => 'button title',
  'description' => 'button desc',
  'confirm'     => "Вы точно этого хотите?",
),
````

Делаем что-то на JS:
````
jQuery(document).ready(function(){
  $('body').on( 'click', '#my_button_id', function(){

    // set data
    var data = {
    };

    // add action
    data.action = "";

    // do request
    $.ajax({
      url: ajaxurl,
      type: "POST",
      data: data,
      dataType: "json",
      success: function(data) {
        alert("my button!");
      },
      error: function(data){

      }
    });

  });
});
````

Вариант 2. Кнопка с простым ajax обработчиком. 

Есть возможность вывести сообщение после успешного выполнения.

В переменной $_POST можно получить id поста, от куда была вызвана функция.

Подключаем:
````
array(
  'field_type'  => 'button',
  'btn_value'   => 'Чудо Кнопка + Ajax',
  'title'       => 'button + ajax title',
  'description' => 'button + ajax desc',
  'confirm'     => "Вы точно этого хотите?",
  // if need ajax
  'ajax'        => true,
  'ajax_action' => 'button_ajax_action',
  'set_timeout' => 1000
),
````

Делаем что-то на PHP:
````
// add_action( "wp_ajax_{ajax_action}", "name_function" ); - синтаксис подключения хука
add_action( 'wp_ajax_button_ajax_action', 'button_ajax_action' );
function button_ajax_action(){
  exit( 'Готово' );
}
````



## UI_Map

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать первые три параметра. Остальное опционально.

Настройки по умолчанию:
````
array(
  'field_type'   => 'map',
  'field_name'   => 'map',
  'title'        => 'map title',
  'description'  => '',
),
````


## UI_HTML

Работает в конструкторах: WPS_MetaBox, WPS_OptionPage, WPS_TermFields.

Необходимо указать первые три параметра. Остальное опционально.

Настройки по умолчанию:
````
array(
  'field_type'   => 'html',
  'field_name'   => 'html',
  'title'        => 'html title',
  'description'  => '',
  'content'      => ''
),
````