* ```transform```  
  - ```translate(x,y)```
  - ```translateX(value)```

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
