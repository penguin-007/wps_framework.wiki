## New Post Type Builder Class.

- Регистрирует новый тип записей
- Регистрирует таксономии для типа записей
- Создаёт файлы archive и single для типов записей

Пример использования:

````
new WPS_CustomType(
  array(
    ## Create Files
    'create_archive_file' => false,
    'create_single_file'  => false,

    ## Post Type Register
    'register_post_type' => array(
      'post_type' => 'custom_post_name', // 1) custom-type name
      // labels
      'labels'    => array(
        'name'          => 'PostType2',
        'singular_name' => 'PostType2', 
        'menu_name'     => 'PostType2'
      ),
      // supports_label
      'supports_label' => array(
        'title',
        //'thumbnail', 
        //'editor',
        //'custom-fields',
      ),
      // rewrite
      'rewrite' => array(
        'slug'         => 'custom_post_name', // 2) custom-type slug
        'with_front'   => false,
        'hierarchical' => true
      ),
      // general
      'general' => array(
        // if need remove in query
        //'query_var'           => false, 
        //'publicly_queryable'  => false,
        //'exclude_from_search' => true,
        'taxonomies'        => array('name_cat'), // 3) 
        'menu_icon'         => 'dashicons-star-empty', // 4) https://developer.wordpress.org/resource/dashicons/
      )
    ),

    ## Create Taxonomy 
    'register_taxonomy' => array(
      // tax
      array (
        'taxonomy_name' => 'name_cat',         // 1) 
        'setting' => array(
          'label'             => 'Таксономия', // 2) 
          'hierarchical'      => true,
          'public'            => true,
          'query_var'         => true,
          'rewrite'           => array( 
            'slug'         => 'name_cat',      // 3)
            'with_front'   => true,
            'hierarchical' => true
          ),
          'show_admin_column' => true, 
          'show_ui'           => true 
        )
      ),
      // tax
    )

  )
);

````

- ********labels******** - имя типа записи в админке
- ********supports_label******** - поддерживаемые поля
- ********rewrite******** - параметры перезаписи "rewrite"
- ********general******** - остальные насройки

По умолчанию general имеет настройки:

````
$general_defaults = array(
  'public'            => true,
  'show_ui'           => true,
  'has_archive'       => true,
  'capability_type'   => 'post',
  'show_in_menu'      => true,
  'query_var'         => true, 
  'show_in_nav_menus' => true,
);

````


- ********register_taxonomy******** - регистрация таксономий