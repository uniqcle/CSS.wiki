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

```https://active-vision.ru/icon/box-shadow/```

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
