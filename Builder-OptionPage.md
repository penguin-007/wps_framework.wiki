Класс-конструктор для страниц настроек первого и второго уровня.


1. Пример добавления страницы первого уровня:

````
new WPS_OptionPage(
  array(
    // menu_setting
    'menu_setting' => array(
      'page_title' => 'Пример страницы',
      'menu_title' => 'Пример страницы',
      'capability' => 'administrator',
      'menu_slug'  => 'wps_theme_settings_test',
      'icon'       => ''
    ),
    // menu_setting
    'fields'    => array(
      // FIELDS
    )
  )
);
````

- ********capability******** - права доступа к странице
- ********menu_slug******** - уникальный id страницы опций, по которому можно будет получить данные


2. Пример добавления страницы второго уровня:

````
new WPS_OptionPage(
  array(
    // submenu_setting 
    'submenu_setting' => array(
      'submenupos' => "wps_theme_settings_test",
      // если нужно добавить в меню типа записей - 'submenupos' => "edit.php?post_type=custom_post2",
      'page_title' => 'Пример подстраницы',
      'menu_title' => 'Пример подстраницы',
      'capability' => 'administrator',
      'menu_slug'  => 'wps_theme_settings_sub_test',
    ),
    // submenu_setting 
    'fields'    => array(
      // FIELDS
    )
  )
);
````

- ********submenupos******** - местоположение страницы второго уровня
- ********menu_slug******** - уникальный id страницы опций, по которому можно будет получить данные


3. Для добавления полей на уже существующие страницы есть два хука-фильтра:
- "option_page_content__bedore" - добавит поля в начало страницы
- "option_page_content__after" - добавит поля в конце страницы

Например, чтобы добавить UI элементы в начало страницы модуля почты:
1. Создаем add_filter, вторым параметром передаём название функции
2. В параметры функции обязательно передаём два параметра $arr, $slug
3. Функция должна возращать массив с параметрами полей
4. Функцию return оборачиваем в проверку, где указываем slug страницы, к которой хотим добавить поля

````
add_filter( "option_page_content__after", "add_to_mail_module", 1, 2 );

function add_to_mail_module( $arr, $slug ){
  $arr = array(
    // FIELDS
    array(
      'field_type'  => 'input',
      'field_name'  => 'theme_email_2',
      'title'       => 'E-mail для писем',
      'description' => "Можно ввести несколько почтовых адресов через запятую"
    ),
  );

  // slug option menu
  if ( $slug == "wps_mail_module_settings" ){
    return $arr;
  }
}
````