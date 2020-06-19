### ```margin/padding```

```margin``` – внешний отступ, ```padding``` – внутренний отступ. 
```css
padding: 0;   //для все сторон 0. Px можно не писать
padding: 10px; //для всех сторон 10px
padding-top: 5px; 

padding: 0px 5px 5px 5px; //если у каждой разные стороны
padding: 10px 20px //по 2 значения. Верхний и нижний – 10px, Правый и левый – 20px
```
Аналогично и для  margin. 

```css
margin: 10px auto 5 px auto //Выравнивание слева и справа блока в контейнере
```

### ```height/width```

```css
Width: 550px;   /* ширина блока */
Height: 200px;  /* высота блока */
```

### ```min-width/max-width```

```css
min-width: 650px; 
max-width: 1100px;
```

### ```overflow```

```css
overflow: hidden | auto | scroll | visible   /* что делать с контентом если он не помещается в блок. */
```

###  ```display:block/inline-block```

Свойство Display
```css
display:none;            /* скрывает элемент. */
display:block;           /* превращает встроенный элемент в блочный */
display:inline;          /* превращает блочный элемент во встроенный */
display:inline-block;    /* превращает в блочно-строчный. */
display: table-cell;     /* ячейка таблицы.  */
display:flex;            /* гибкий. Изменяет высоту и ширину блока для поддержки разных дисплеев. Чтобы сайт был адаптивный. */
```
Во встроенных элементах (span, ol) нет верхних и нижних полей. Только левые и правые

inline-block
- ```<a href="#">...</a>```
- ```<i>...</i>```
- ```<b>...</b>```
- ```<em>...</em>```
- ```<strong>...</strong>```
- ```<font>...</font>```
- ```<img>```
- ```<input>```

block
 
- ```<h1>...</h1>```
- ```<h2>...</h2>```
- ```<h3>...</h3>```
- ```<h4>...</h4>```
- ```<h5>...</h5>```
- ```<h6>...</h6>```
- ```<li>…</li>```
- ```<legend>…</legend>```
- ```<nav>…</nav>```
- ```<ol>…</ol>``` 
- ```<article>…</article>```
- ```<aside>…</aside>```
- ```<body>…</body>```
- ```<blockquote>…</blockquote>```
- ```<div>…</div>```
- ```<fieldset>…</fieldset>```
- ```<footer>…</footer>```
- ```<form>...</form>```
- ```<header>…</header>```
- ```<output>…</output>```
- ```<p>…</p>```
- ```<pre>…</pre>```
- ```<section>…</section>```
- ```<ul>…</ul>```
 
```css
.menu ul{
	 display: none;
}

.menu li:nth-child(1):hover ul{
	display: block;
}
```

### ```visibility```

```css
visibility: hidden;   /* Скрывает, но блок остается под контент */
display:none;  /* Скрывает даже контент */
```

### ```box-shadow```  
```css
box-shadow: 5px 5px 20px blue; /*  по оси x / по оси y / размытость / цвет тени */
```

### ```resize```

Изменение блока

```css
resize: both/vertical/horizontal/none
```

### ```transform: rotate() / translate() / scale() / skew() / matrix()```

Трансформация элементов

```css
transform: rotate();  /* Поворот элемента */
```
```css
transform: rotate(30deg);  
/* Обычно прописывается для браузеров -webkit- */
transform: rotate(-80deg);
```

transform: translate(); Смещение элемента. Сдвигает его.

transform: translate(30px, 30px); по оси х и y


transform: scale(); изменяет размеры изображения. 

Transform: scale(1,1); 1 к 1. 
Transform: scale(2,3); ширина 2, высота 3. 

Transform: skew(30deg, 30deg); наклон блока. 

Transform: matrix(1.2, 0.2, ); 

6 параметров:
1.2 Ширина элементов. Соответствует scale.
0.2 наклон по горизонтале. Значение skew. (20% градусов. 0.3 – 30% итд).
Наклон по вертикали. 
Подробнее https://html5book.ru/css3-transform/  

```css
.new{
	width: 300px;
	height: 300px;
	background-color: red;
	margin-left: 200px;
	box-shadow: 5px 5px 5px blue;
	-webkit-transition: 
		transform 1s linear;
}

.new:hover{
-webkit-transform: rotateX(200deg) ;
}
```