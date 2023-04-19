```
https://necolas.github.io/normalize.css/
```

```html 
<link rel = "stylesheet" type = "text/css" href = "/css/style.css">
```
**Подключение стилей к другой таблице стилей**

```css
@import url ("ps.css");
```

```css
@media only screen and (max-width: 1200px){
}

@media only screen and (max-width: 992px){
}

@media only screen and (max-width: 767px){
}

@media onlcy screen and (max-width: 480px){
}
```

Для адаптированной вёрстки
```css
/* Mobile  */
@media only screen
and (min-device-width: 320px)
and (max-device-width: 560px) {

	/* Cюда уже пишем все стили*/
	.header{
		...
	}
	.body{
		...
	}
}
```	