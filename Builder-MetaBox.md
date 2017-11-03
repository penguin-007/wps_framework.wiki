Класс-конструктор произвольных полей на страницы типа "Page, Post Type, Page Template".

Чтобы создать группу полей, необходимо создать объект класса "WPS_MetaBox" и передать в конструктор массив параметров:

````
new WPS_MetaBox(
  array(
    'meta_box_name'   => 'Заголовок',
    'post_types'      => array( 'custom_post' ),
    'page_templates'  => array( 'templates/home-page.php' ),
    'meta_box_groups' => array(
      // Group fields
      array(
        'title'    => 'Подзаголовок',
        'fields'   => array(
          // FIELDS
        )
      ),
      // Group fields
    )
  )
);
````
- ********meta_box_name******** - заголовок (обязательно)
- ********post_types******** - массив "post type" записей, если передать 'page' - выведет поля для всех страниц
- ********page_templates******** - массив "page template". Необходимо указать путь к файлу, относительно корня темы
- ********meta_box_groups******** - массив обертка, позволяет группировать поля
- ********fields******** - массив полей