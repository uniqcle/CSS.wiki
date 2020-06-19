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

<details> 
<summary>  inline-block </summary> 

- ```<a href="#">...</a>```
- ```<i>...</i>```
- ```<b>...</b>```
- ```<em>...</em>```
- ```<strong>...</strong>```
- ```<font>...</font>```
- ```<img>```
- ```<input>```

</details>

<details> 
<summary>  block </summary> 
 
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

</details>
 
```css
.menu ul{
	 display: none;
}

.menu li:nth-child(1):hover ul{
	display: block;
}
```

### ```float```

Обтекание

```css
float: right;  - обтекание
```
```css
.pic
{
	border: 1px solid #000000;
	float: right;
}

/ *.clear очистка обтекания. Создается пустой блок <div class =”clear”></div> с классом. */
{
	clear: both | left | right; 
}
```

### ```overflow```

```css
overflow: hidden | auto | scroll | visible   /* что делать с контентом если он не помещается в блок. */
```

### ```background```

Short Record
```css
background: [background-color] [background-image] [background-repeat] [background-attachment] [background-position];
background: url("../image/tel.jpg") no-repeat fixed 0 220px; 
```

```css
background-color: #E9604E / transparent; /* фоновый цвет | прозрачный */
```

```css
background-image: url(../images/template.png); 
```

```css
background-repeat: no-repeat; 
background-repeat: repeat-x; /* картинка повторяется по горизонтали */
background-repeat: repeat-y; /* картинка повторяется по вертикали */
```

```css
background-position: 2px 2px;
```

```css
background-attachment: fixed; /* закрепление */
```

```css
background-size: cover | contain; /* cover- фон приспосабливается к ширине блока */ 
background-size: 1000px 800px;  /* Работает после определения background. */
```

```css
background: none;  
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


### gradient
```css
	background: -webkit-linear-gradient(10deg, #fff 10%, #000 80%);
	/* 10 deg - наклон градиента */ 
	/* #fff - первый цвет */
	/* #000 - второй цвет цвет */
	Проценты размытия
```

### ```position:absolute/relative/fixed```

Существует понятие ```«document flow»``` или ```«поток документа»```. Оно определяет то, как располагаются элементы на HTML-странице.

Абсолютно позиционированные элементы исключаются из потока.
Другие элементы как бы перестают их замечать и то место, где располагается абсолютно позиционированный элемент, считают пустым.

```css
/* Absolute Position  */
#pic
{
	position: absolute;
	top: 20px;
	top: 10px;
}

/* Relative Position. Блок в блоке. <div relative> <div absolute> </div></div> 
Блок с абсолютным позиционированием двигается по блогу относительного. */ 
relative

/* Закрепленный */
fixed
```


### ```z-index```
```css
z-index: 1;
z-index: 2; 
// тот у кого z-индекс больше, тот и ближе к нам. 
```

### ```transform: rotate() / translate() / scale() / skew() / matrix()```

```transform: rotate();``` Поворот элемента

```css
transform: rotate(30deg);  
/* Обычно прописывается для браузеров -webkit- */
transform: rotate(-80deg);
```

```transform: translate(); ``` Смещение элемента. Сдвигает его.

```css
transform: translate(30px, 30px); /* по оси х и y */
```

```transform: scale();``` Изменяет размеры изображения.

```css
transform: scale(1,1); 1 к 1. 
transform: scale(2,3); /* ширина 2, высота 3. */ 
```

```transform: skew()``` Наклон блока.

```css
transform: skew(30deg, 30deg);  
```

```transform: matrix()``` Матрица преобразований

```css
transform: matrix(1.2, 0.2, ); 
```
 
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

### ```-webkit-transition```


```-webkit-``` Без префиксов не работает. 
```css
.new{
	width: 300px;
	height: 300px;
	background-color: red;
	margin-left: 200px;
	-webkit-transition: margin-left 1s linear, width 1s linear;
}

.new:hover{
margin-left: 220px;
width: 200px;
}
```


### Animation

1 способ:
```css
/* Инициализация анимации */
@-webkit-keyframes myanimation{
	
	from{
		width: 300px;
	}
	
	to{
		width: 330px;
		background-color: blue;
	}

}

.new{
	width: 300px;
	height: 300px;
	background-color: red;
	margin-left: 200px;
	box-shadow: 5px 5px 5px blue;
	-webkit-animation: myanimation 5s; /* Вызов анимации */
}

.new:hover{
-webkit-animation: myanimation 10s; 
}
```

2 способ:
```css
/* Инициализация анимации %% считается от установленного параметра при вызове*/
@-webkit-keyframes myanimation1{
	0%{background: black;}
	25%{background: red;}
	50%{background:green;}
	75%{background:yellow;}
	80%{background: blue;}
}

.new{
	width: 300px;
	height: 300px;
	background-color: red;
	margin-left: 200px;
	box-shadow: 5px 5px 5px blue;
	-webkit-animation: myanimation1 15s; /* Вызов анимации */
}
```
