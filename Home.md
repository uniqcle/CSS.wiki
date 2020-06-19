## Include CSS
```html 
<link rel = "stylesheet" type = "text/css" href = "/css/style.css">
```
**Подключение стилей к другой таблице стилей**

```css
@import url ("ps.css");
```	

## CSS Selectors
```
Селектор 
{
Свойство: значение;
Свойство: значение;
…
Свойство N: значение;
}
```
Сафари, Хром ```-webkit-``` /  Мозила ```-moz-``` / Опера  ```-o-``` / Explorer ```–ms-```

### Tag Selectors
```css
p
{
color: #404040;
}
```
### Class Selectors
```css
.new
{
color: #404040;
}
```
```html
<p class = "new"> </p>
```
### ID Selectors
```css
#myList
{
color: #404040;
}
```
```html
<h2 id = "myList">  </p>
```
### Attribute Selectors
Конкретизирует выбор тэга без добавления идентификатора или селектора. 
```css
img[alt]{  
…  // у которых прописан alt Фото или можно какой другой альт. 
} 
```
```html
Input[type="text"]{
…
}

<img src = "" alt = "фото">
<input type = “text”> 
```