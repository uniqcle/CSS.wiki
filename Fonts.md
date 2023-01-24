### Including Fonts
```css
@font-face {
  font-family: "Roboto";
  src:
    local("Roboto Regular"),
    url("roboto.woff") format("woff");
}

@font-face{
	font-family: "Open Sans"; 
	src: url('../fonts/OpenSans.ttf');
}


sans-serif – без засечек
serif – с засечками
monospace - комьпютерные

p{
font-family: Verdana, Tahoma, sans-serif;
}
```

### Short Record
```css
p
{
Font-style: Italic; 
Font-weight: bold; 
Font-size: 18px; 
Font-family: Tahoma; 
```
или 
```css
font: [font-style] [font-weight] [font-size] [line-height][font-family]; 
}
```

### Font Size 
```%``` - Проценты. По умолчанию, 100%

```em``` – единицы. 1.1em (110%), 1.2 (120%)

```px``` – пиксели. По умолчанию 16 пикселей

Редко встречаются:
```
Pt
Medium, small, large

p
{
font-size: 16px; 
}
```

### Bold, Cursive
```css
.new
{
font-style: Italic  //курсив
font-weight: normal | bold | 100-900; //насыщенность шрифта. По умолчанию 400 – normal, 700 - полужирный
}
```