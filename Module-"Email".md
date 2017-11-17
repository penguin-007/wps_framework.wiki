Универсальная почта с использованием ajax.

Зачем:
* Простое подключение к форме любой сложности
* Возможность создавать шаблоны письма
* Сохранение писем в админ-панели
* Адрес получателя указывается в админ-панели (есть возможность указывать разные адреса для разных форм)
* Можно использовать методы класса почты в расширениях темы

Примечание:
* Адрес отправки указывается в настройках шаблона и является общим для всех форм.
* Значения поля "name" выступают в роли описания к полям в теле письма. Можно использовать кирилли́ческий алфавит.

***

### Использование:

Для подключения формы необходимо:
1. присвоить форме класс "wps_form_js"
2. встроить скрытые поля с настройками формы


### Разработчику:

1. Кнопка отправки может быть реализована любым тегом но обязательно должна содержать "type=submit'"
2. На время обработки формы кнопке и самой форме присваивается сласс "sending"
3. После успешной отправки формы кнопке и самой форме присваивается класс "success" на 2,5 сек
4. Если отправка не удалась по причине не указанного e-mail - в консоли выведется соответствующая ошибка


### Пример формы:

````
<form class="wps_form_js" data-callback="test" >

  <input type="text" name="fio">
  <input type="tel"  name="phone">

  <!-- или -->
  <input type="text" name="ФИО">
  <input type="tel"  name="Телефон">

  <!-- если надо поле с файлом (пока работает только с одним) -->
  <input type="file" name="file">

  <!-- hidden input -->
  <input type="hidden" name="form_subject"  value="Тема">
  <input type="hidden" name="form_title"    value="Заголовок">
  <input type="hidden" name="form_redirect" value="spasibo-za-obrashhenie/">
  <input type="hidden" name="email_path"    value="theme_email_2">
  <input type="hidden" name="form_template" value="register">
  <!-- hidden input -->

  <input type="submit" value="Отправить">
  <!-- предпочтительней использовать button -->
  <button type="submit" >Отправить</button>

</form>

````
- ********form_subject******** - Тема письма (Обязательное) 
- ********form_title******** - Заголовок формы (Обязательное)
- ********form_redirect******** - (Опционально). Страница, на которую будет совершен переход после отправки формы. Указать относительную ссылку без слеша в начале. 
- ********email_path******** - (Опционально). Если есть необходимость указать другой e-mail, передаём сюда id произвольного поля со страницы настроек модуля (предварительно создать). Если по какой-то причине e-mail из этого поля будет недоступен - будет взят основной e-mail.
- ********form_template******** - (Опционально) Имя файла с шаблоном, путь к файлу должен быть "wps_config/mail_template/form_template.php"
- ********data-callback=""******** - название функции, которая будет запущена после успешной отправки письма


### Подключение callback на стороне js:
````
var MailActions = {};
MailActions.test = function(){
  alert();
}
// Где "test" имя метода, который нужно вызвать
// Подключать в глобальной области видимости
````

### Методы:

## render_message - формирует тело сообщения
- принимает один параметр $_POST
````
render_message($_POST);
````

- дополнительные параметры:
````
$_POST["form_title"];    // заголовок формы
$_POST["form_template"]; // имя файла, путь к файлу должен быть "wps_config/mail_template/form_template.php"
````

## send_email - отправляет сообщение
- принимает массив параметров $args
````
send_email(array(
  "to"            => $to,
  "from"          => $from,
  "sender"        => $sender,
  "subject"       => $subject,
  "message"       => $message,
  "attachments"   => $_FILES,
));
````
- ********to******** - куда отправлять
- ********from******** - от кого
- ********sender******** - отправитель
- ********subject******** - тема письма
- ********message******** - тело письма
- ********attachments******** - вложения

- возвращает
````
$result['location']; в случае редиректа
````

## send_email__smtp - отправляет сообщение используя SMTP
- принимает массив параметров $args
````
send_email__smtp(array(
  "to"            => $to,
  "from"          => $from,
  "sender"        => $sender,
  "subject"       => $subject,
  "message"       => $message,
));
````

- для работы требует указать данные SMTP в файле темы, например, в wps_cinfig
````
define( 'WPS__SMTP_HOST',   '' ); // The hostname of the mail server
define( 'WPS__SMTP_USER',   '' ); // Username to use for SMTP authentication
define( 'WPS__SMTP_PASS',   '' ); // Password to use for SMTP authentication
define( 'WPS__SMTP_FROM',   '' ); // SMTP From email address
define( 'WPS__SMTP_PORT',   '25' );  // SMTP port number - likely to be 25, 465 or 587
define( 'WPS__SMTP_SECURE', 'tls' ); // Encryption system to use - ssl or tls
````