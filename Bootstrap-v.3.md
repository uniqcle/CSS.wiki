### Grid 
```html
<!-- Основной класс .container -->
<div class="container">
  ...
</div>

<!-- Растягивающий --> 
<div class="container-fluid">
  ...
</div>
```
```
col-lg-       1170px (для больших экранов)
col-md-       960px  (для ноутбуков)
col-sm-       750px  (планшетов)
col-xs-       (auto)(телефонов)	

Не отображает элементы
.d-none и d-{sm,md,lg,xl}-none  

Сдвиг столбцов
col-md-offset-*  сдвиг на опредленное количество. Соответствует margin-left
col-md-push-*    слева –> направо
col-md-pull-*    справа <- налево
```

### Typography
```html
<small></small> - 85% от того текста, в котором находится тег <small>

<mark>Маркировка текста. Выделение текста среди другого текста</mark>

<p class = "text-left">Равнение по левому краю</p>
<p class = "text-center">Равнение по центру</p>
<p class = "text-right">Равнение по правому краю</p>
<p class = "text-justify">Равнение по обоим краям</p>
<p class = "text-nowrap">Текст без переносов</p>

<blockquote class = "blockquote-reverse">Умная мысль  // текст выравнивает по правому краю
			<footer>Footer</footer> // подпись к цитате
</blockquote>

<p class = "text-uppercase">ВЕРХНИЙ РЕГИСТР</p>
<p class = "text-lowercase">НИЖНИЙ РЕГИСТР</p>
<p class = "text-capitalize">Буквы С ЗАГЛАВНОЙ</p>

<pre> Текст учитывает пробелы </pre>
<code>Для строк кода </code>

<p class = "text-muted">Выделение серым цветом</p>
<p class = "text-primary">Выделение синим цветом</p>
<p class = "text-success">Выделение зеленым цветом</p>
<p class = "text-info">Выделение синим цветом</p>
<p class = "text-wraning">Темно-красным цветом</p>
<p class = "text-danger">Красный цвет</p>

<p class = "bg-primary">Выделение синим цветом</p>
<p class = "bg-success">Выделение зеленым цветом</p>
<p class = "bg-info">Выделение синим цветом</p>
<p class = "bg-wraning">Темно-красным цветом</p>
<p class = "bg-danger">Красный цвет</p>
```

### Table
```html
<table class="table">
  ...
</table>
```
```
.table-striped  - в виде «зебры»
.table-bordered – определяет границы
.table-hover  - отображает курсор строк при наведении
.table-condensed  - более компактная таблица
```

Контекстные классы для выделения отдельных строк или ячеек: ```.active```  ```.success```  ```.info```  ```.warning```  ```.danger```

Адаптивная таблица
```html
<div class="table-responsive">
  <table class="table">
    ...
  </table>
</div>
```

### Forms

Формы в меню
```html
<form class = "navbar-form navbar-right">
        <div class = "form-group">
                 <input type = "text" name = "" value  = "" placeholder = "email" class = "form-control">
        </div>
        <div class = "form-group">
                  <input type = "password" placeholder = "password" class = "form-control">
        </div>        
<button type = "button" class = "btn btn-success">Вход</button>        
 </form>
```

### Buttons

Темы для кнопок:
```html
    <a href="#" class = "btn btn-default active">Кнопка</a>
    <a href="#" class = "btn btn-primary">Кнопка</a>
    <a href="#" class = "btn btn-success">Кнопка</a>
    <a href="#" class = "btn btn-warning">Кнопка</a>
    <a href="#" class = "btn btn-info">Кнопка</a>
    <a href="#" class = "btn btn-danger">Кнопка</a>
    <a href="#" class = "btn btn-link">Кнопка</a>
```

```btn-lg```, ```.btn-sm```, ```.btn-xs``` Размер кнопки

```.active```, ```.disabled``` Активная и неактивная кнопка

```.btn-block``` Занимает всю ширину родительского блока

```.btn-group``` Группировка в панель кнопок

```html
<div class = “btn-toolbar”>
<div class="btn-group btn-group-vertical">
    <a href="#" class = "btn btn-primary">Кнопка</a>
    <a href="#" class = "btn btn-success">Кнопка</a>
    <a href="#" class = "btn btn-warning">Кнопка</a>
</div>
</div>
```
```
.btn-group-lg увеличивает размер группы кнопок
.btn-group-justified – на всю ширину ряда, в котором они находятся. 
.btn-group-vertical – устанавливает верникально

.btn-toolbar – для перехода на другую строку. 
```
 
Выпадающие кнопки
```html
<div class = "btn-group">
      <button type = "button" class = "btn btn-primary">Profile</button>
      <a href = "#" class = "btn btn-primary dropdown-toggle" data-toggle = "dropdown"> <span class = "caret"></span></a>
                            <ul class = "dropdown-menu">
                               <li><a href="#">Link</a> </li>
                               <li><a href="#">Link</a> </li>
                               <li><a href="#">Link</a> </li>
                               <li><a href="#">Link</a> </li>
                               <li><a href="#">Link</a> </li>
                             </ul>
</div>
```

### GlyphIcons
```html
<button class = "btn btn-success">
	<i class = "glyphicon glyphicon-ok"></i>
		ОК
</button>


<span class = "badge">343</span>
```
А также ```http://fontawesome.io/icons/```

### Menu

<details> 
<summary> Top Menu </summary> 

```html
    <div class="container">
        <div class="row">
            <nav class = "navbar navbar-default">
                <div class = "navbar-header">
                    <button type = "button" class = "btn btn-default navbar-toggle" data-toggle = "collapse" data-target = "#menu">
                        <span class = "icon-bar"></span>
                        <span class = "icon-bar"></span>
                        <span class = "icon-bar"></span>
                    </button>

                    <div class = "navbar-brand">Logo</div>
                </div>

                <div class = "collapse navbar-collapse" id = "menu">
                    <ul class = "nav navbar-nav">
                        <li><a href = "#">Главная</a></li>
                        <li><a href = "#">О компании</a></li>

                        <li class = "dropdown">
                        <a href = "#" class = "dropdown-toggle" data-toggle = "dropdown">Каталог <b class = "caret"></b></a>
                            <ul class = "dropdown-menu">
                                <li><a href = "#">Каталог</a></li>
                                <li><a href = "#">Каталог</a></li>
                                <li><a href = "#">Каталог</a></li>
                                <li><a href = "#">Каталог</a></li>
                                <li><a href = "#">Каталог</a></li>

                            </ul>
                        </li>
                        <li><a href = "#">Контакты</a></li>
                        
                    </ul>

                    <ul class = "nav navbar-nav navbar-right">
                        <li class = "dropdown">
                        <a href = "#" class = "dropdown-toggle" data-toggle = "dropdown">
                        Link <b class = "caret"></b> </a>
                            <ul class = "dropdown-menu">
                                <li><a href = "#">LInk</a></li>
                                <li><a href = "#">Link 2</a></li>
                            </ul>
                        </li>
                        <li><a href = "#">Link</a></li>
                    </ul>
                </div>
            </nav>
        </div>
```

</details>

### Panels

<details> 
<summary>  Panels </summary> 

```html
<div class="panel panel-default">
  <div class="panel-heading">Panel heading without title</div>
  <div class="panel-body">
    Panel content
  </div>
</div>

<div class="panel panel-default">
  <div class="panel-heading">
    <h3 class="panel-title">Panel title</h3>
  </div>
  <div class="panel-body">
    Panel content
  </div>
<div class="panel-footer">Panel footer</div>
</div>
```

</details>

### Accordion

<details> 
<summary>  Accordion </summary> 

```html
<div class = "panel-group" id="accordeon">
      <div class="panel panel-default">
           <div class="panel-heading">
              <h4 class = "panel-title">
              <a href = "#collapse1" data-parent = "#accordeon"  data-toggle = "collapse">Открыть первый слайд1</a></h4>
           </div>
       <div class="collapse panel-collapse in" id = "collapse1">
            <div class="panel-body">
             Lorem ipsum dolor sit amet, consectetur adipisicing elit. Consequuntur dolore natus autem repudiandae laudantium maxime ullam earum, sapiente, error deleniti reprehenderit architecto a, ab inventore exercitationem optio! Quidem, pariatur, rerum?
             </div>
       </div>
       </div>
                   
      <div class="panel panel-default"></div>
      <div class="panel panel-default"></div>
</div>

<!-- чтобы другие вкладки скрывались, нужно добавить data-parent = "#accordeon" в ссылки --> 
```

</details>

### Modal

<details> 
<summary>  Modal Windows </summary> 

```html
<li><a href = "#tab1" data-toggle = "modal">Link 1</a></li>


 <div class = "modal fade" tabindex = "-1" id = "modal">
         <div class = "modal-dialog modal-lg">
               <div class = "modal-content">
                      <!--Заголовок модального окна -->
                <div class = "modal-header">
                   <button class = "close" data-dismiss = "modal">x</button>
                                <h4 class = "modal-title">Title</h4>
                   </div>
                            <!--Тело модального окна -->
                            <div class = "modal-body">
                                Содержание модального окна
                            </div>
                            <!--Футер модального окна -->
                            <div class = "modal-footer">
                                <button type = "button" class = "btn btn-danger" data-dismiss = "modal">
                                Закрыть
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
```

</details>

```https://codepen.io/NielsVoogt/pen/XWjPdjO```

### Tabs

<details> 
<summary>  Tabs </summary> 

```html
<!--Вкладки --> 
<div class = "tabs">

<!--Навигация по вкладкам --> 
<ul class = "nav nav-tabs">
   <li class = "active"><a href = "#tab1" data-toggle = "tab">Tab 1</a></li>
   <li><a href = "#tab2" data-toggle = "tab">Tab 2</a></li>
   <li><a href = "#tab3" data-toggle = "tab">Tab 3</a></li>
</ul>

<!--Содержание вкладок -->
<div class = "tab-content">

<div class="tab-pane fade in active" id = "tab1">
…
</div>

<div class="tab-pane fade" id = "tab2">
…
</div>

<div class="tab-pane fade" id = "tab3">
…
</div>
</div>

</div>
<!-- закрытие вкладок-->


Стилизация вкладок под кнопки  - pills
<ul class = "nav nav-pills">
            <li><a href = "#home" data-toggle = "pill">Home</a></li>
            <li><a href = "#profile" data-toggle = "pill">Profile</a></li>
            <li  class = "active"><a href = "#message" data-toggle = "pill">Messages</a></li>
            <li><a href = "#set" data-toggle = "pill">Settings</a></li>
        </ul>

        <div class = "tab-content">
            <div class = "tab-pane fade" id = "home">Вкладка домой</div>
            <div class = "tab-pane fade in" id = "home">Вкладка профиль</div>

            <div class = "tab-pane fade" id = "message">Вкладка Сообщения</div>
            <div class = "tab-pane fade" id = "set">Вкладка Настройки</div>
        </div>
Fade – придает плавность при переключении
In – устанавливает вкладку по умолчанию при загрузке страницы
```

</details>

### JS Collapse/Spoiler

<details> 
<summary>  JS Collapse/Spoiler </summary> 

```html
<a href="#col" class = "btn btn-primary spoiler collapsed" data-toggle = "collapse">Link</a>

<div class = "collapse well" id = "col">
Lorem ipsum dolor sit amet, consectetur adipisicing elit. Hic corrupti cupiditate similique quis consectetur. Reiciendis impedit, laborum cum architecto, illo iure, quo sit unde obcaecati repellendus corporis beatae est maiores.
</div>

Класс in дополнительно открывает скрытый текст. 

.collapsed дополнительно устанавливается для ссылки и позволяет определить, когда ссылка открыта и закрыта. 
collapsed спойлер закрыт. 
collapsed отсутствует спойлер открыт. 

Правки в css

a.spoiler:before{
	content: "-";
 }

 a.spoiler.collapsed:before{
 	content: "+";
 }

```

</details>

### Tips

<details> 
<summary>  Tips </summary> 

```html
<button type = "button" class = "btn btn-link" data-toggle = "tooltip" title = "Lorem ipsum dolor sit amet" data-target = "#" data-placement = "top right bottom left">dfdfdfdf</button>

В конце добавляется скрипт
[data-toggle = "tooltip"]для всех
a[data-toggle = "tooltip"] – для ссылок

<script>
      $(document).ready(function(){
        $('[data-toggle = "tooltip"]').tooltip();
      });
</script>

А это всплывающее окно

<button type = "button" class = "btn btn-success" data-toggle = "popover" title = "Заголовок окна" data-content = "Сообщение в окне" data-trigger = “hover”>Link</button>


    <script>
      $(document).ready(function(){
        $('[data-toggle = "popover"]').popover();
      });
    </script>
```

</details>

``` https://itchief.ru/bootstrap/popovers ```

``` http://bootstrap-3.ru/javascript.php# ```

### Slider

<details> 
<summary>  Slider </summary> 

```html
<div class = "carousel slide" id = "carousel">
            <!--Индикаторы слайдов --> 
            <ol class = "carousel-indicators">
                <li class = "active" data-target = "#carousel" data-slide-to = "0"> </li>
                <li data-target = "#carousel" data-slide-to = "1"></li>
                <li data-target = "#carousel" data-slide-to = "2"></li>
            </ol>

            <!--Слайды--> 
            <div class = "carousel-inner">
                <div class = "item active">
                    <img src = "slide.jpg">
                    <div class = "carousel-caption">
                    <h3>Заголовок слайда</h3>
                    <p>Lorem ipsum dolor  </p> 
                    </div>
                </div>
                <div class = "item">
                    <img src = "slide.jpg">
                    <div class = "carousel-caption">
                    <h3>Заголовок слайда</h3>
                    <p>Lorem ipsum dolor sit  </p> 
                    </div>
                </div>
                <div class = "item">
                    <img src = "slide.jpg">
                    <div class = "carousel-caption">
                    <h3>Заголовок слайда</h3>
                    <p>Lorem ipsum dolor sit  </p> 
                    </div>
                </div>
            </div>

            <!--Ссылка влево и ссылка вправо --> 
            <a href = "#carousel" class = "left carousel-control" data-slide = "prev">
                <span class = "glyphicon glyphicon-chevron-left"></span>
            </a>
            <a href = "#carousel" class = "right carousel-control" data-slide = "next">
                <span class = "glyphicon glyphicon-chevron-right"></span>
            </a>

        </div>
        </div>
```

</details> 

### Progress Bar

<details> 
<summary>  Progress Bar </summary> 

```html
<div class="progress">
    <div class="progress-bar progress-bar-primary" style = "min-width: 2%; width:37%; ">
10%
    </div>
</div>
     
           
<div class="progress">
    <div class="progress-bar progress-bar-success progress-bar-striped active" style = "width:50%;">
   </div>
</div>

<div class="thumbnail">
                    <img src = "http://placehold.it/400x240">
                    <div class="caption">
                        <h4><a href = "#">Название статьи</a></h4>
                        <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Facere provident soluta illo  </p>
                        <a href = "#" class = "btn btn-success">Подробнее</a>
                    </div>
</div>
```

</details> 

<details> 
<summary>  Pagination </summary> 

```html
<nav class = "text-center">
        <ul class = "pagination">
            <li>
            <a href = "#"><span aria-hidden="true">&laquo;</span></a>
            </li>
            <li class = "active"><a href="#">1</a></li>
            <li><a href="#">2</a></li>
            <li><a href="#">3</a></li>
            <li>
            <a href = "#"><span aria-hidden="true">&raquo;</span></a>
            </li>
        </ul>
</nav>

    <nav>
        <ul class = "pager">
            <li><a href="#"> &larr; Назад</a></li>
            <li><a href="#">Вперед &rarr; </a></li>
        </ul>
    </nav>

    <nav>
        <ul class = "pager">
            <li class = "previous"><a href="#"> &larr; Назад</a></li>
            <li class = "next disabled"><a href="#">Вперед &rarr; </a></li>
        </ul>
    </nav>
```

</details>

### BreadCrumbs

<details> 
<summary>  Breadcrumbs </summary> 

```html
    <ol class="breadcrumb">
        <li>
        <i class="fa fa-home" aria-hidden="true"></i>
        </li>
        <li><a href="#">Блог</a></li>
        <li><a href="#">Категории</a></li>
        <li><a href="#">Название статьи</a></li>
    </ol>
```

Можно использовать как нумерованный список ul, так и не нумерованный

Если требуется поменять разделители
```html
<div class="container">
    <ol class="breadcrumb">
        <li>
        <a href = "#"><i class="fa fa-home" aria-hidden="true"></i></a>
        </li>
        <li><a href="#">Блог</a></li>
        <li><a href="#">Категории</a></li>
        <li>Название статьи</li>
    </ol>
</div>
```

А в css меняем 
```css
.breadcrumb > li + li:before{
	content: '\f105';
	font-family: FontAwesome;
}
```

</details>
 
Footer ```https://bootsnipp.com/snippets/2q1nr```

### Window Alert

```html
<div class="alert alert-warning">
Lorem ipsum dolor sit amet, consectetur adipisicing elit. Ab delectus autem voluptas, velit in vel harum cumque iure debitis et, ipsam. Saepe ullam ipsam consequatur, recusandae dignissimos odit necessitatibus odio.
</div>
```

Закрывается окно
Вариант 1
```html
<div class="alert alert-warning alert-dismissible">
  <button type = "button" class = "close" data-dismiss = "alert">
  <i class="fa fa-times" aria-hidden="true"></i>
  </button>

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Ab delectus autem voluptas, velit in vel harum cumque iure debitis et, ipsam. Saepe ullam ipsam consequatur, recusandae dignissimos odit necessitatibus odio.
    <a href = "#" class = "alert-link">click</a>
</div>
```

Вариант 2
```html
<div class="alert alert-warning alert-dismissible">
    <button type = "button" class = "close" data-dismiss = "alert">
    <i class="fa fa-times" aria-hidden="true"></i>
     </button>
Lorem ipsum dolor sit amet, consectetur adipisicing elit. Ab delectus autem voluptas, velit in vel harum cumque iure debitis et, ipsam. Saepe ullam ipsam consequatur, recusandae dignissimos odit necessitatibus odio.

<button type = "button" class = "btn btn-default" data-dismiss = "alert">
OK
</button>

<button type = "button" class = "btn btn-danger" data-dismiss = "alert">
Отмена
</button>
```