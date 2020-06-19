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