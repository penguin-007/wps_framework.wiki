## **Подключение "wps_framework":**

- Необходимо скачать родительскую тему "wps_framework" и поместить в папку "themes",
- Создать или скачать дочернюю тему, в которой создать папку "wps_config",
- В файле "functions.php" дочерней темы подключить "wps_framework", пример:

````
// Load the WPS Framework.
require_once( trailingslashit( get_template_directory() ) . 'wps_framework/wps-framework.php' );
new WPS_Framework();

// Sets up theme defaults and registers support for various WordPress features.
add_action( 'after_setup_theme', 'wps__theme_setup' );
function wps__theme_setup() {
  // Load the congif files.
  require_once( trailingslashit( CHILD_DIR ) . 'wps_config/wps_config.php' );
}

````

> "wps__theme_setup()" подключаем файлы, которые будут использовать функционал WPS_Framework.

- Все пути к внутренним файлам необходимо прописывать относительно дочерней темы используя
````
Константа "CHILD_DIR"
get_stylesheet() - Получает название каталога текущей темы.
get_stylesheet_directory() - Получает абсолютный путь до папки темы
get_stylesheet_directory_uri() - Получает URL текущей темы, не содержит слэша на конце. 
````

## Style.css
- В файле style.css дочерней темы указать родительскую тему, пример:
````
/*
Theme Name: 
Template: wps_framework
*/
````


## Настройки

- Для включения дополнительных модулей используйте настроки.

Настройки по-умолчанию:
````
$defaults = array(
  "wps__example_config" => false,       
  'wps__extends_mail'   => false,
  'wps__extends_seo'    => false,
  'wps__extends_cart'   => false,
  'wps__extends_likes'  => false,
  'wps__extends_tinymc' => true,
  'wps__shortcodes'     => true,
);
````

- Пример подключения настроек в config.php дочерней темы:
````
// FrameWork options
$setting = array(
  "wps__extends_mail"   => true,
  "wps__example_config" => true,  
);
update_option( "wps_framework_options", $setting );
````