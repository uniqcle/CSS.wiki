> compile 

 ```
sass sass/index.scss:css/index.css
sass --watch sass/main.scss:css/main.css 
```

### структура

```
sass
 - common
   - _extends.scss
   - _mixins.scss
   - _reset.scss
   - _vars.scss
 - components
 - main.scss
```

<details>
<summary> _reset.scss </summary>

```css
*, *:before, *:after{
    box-sizing: border-box;
    margin: 0; 
    padding: 0; 
}

html, body, div, span, object, iframe, figure, h1, h2, h3, h4, h5, h6, p, blockquote, pre, a, code, em, img, small, strike, strong, sub, sup, tt, b, u, i, ol, ul, li, fieldset, form, label, table, caption, tbody, tfoot, thead, tr, th, td, main, canvas, embed, footer, header, nav, section, video{
    border: 0;
    font-family: inherit;
    vertical-align: baseline;
    text-rendering: optimizeLegibility;
    -webkit-font-smoothing: antialiased;
    text-size-adjust: none;
}

footer, header, nav, section, main{
    display: block;
}

body{
    line-height: 1;
}

ol, ul{
    list-style: none;
}

blockquote, q{
    quotes: none;
}

blockquote:before, blockquote:after, q:before, q:after{
    content: '';
    content: none;
}

table{
    border-collapse: collapse;
    border-spacing: 0;
}


a{
    color: inherit; 
    text-decoration: none;
}

input, button{
    border: none; 
    font-family: inherit;
    font-size: inherit;
    -webkit-appearance: none;
    border-radius: 0;
}

button, input[type="submit"]{
    cursor: pointer; 
    background: none; 
}

input:focus, button:focus{
    outline: none; 
}

img {
    display: block; 
    max-width: 100%; 
}
```

</details>

### переменные

```css
/* variables */ 
$content-width: 1250px; 
$color: orange; 
$height: 250px; 
```

### ```%extend{}```

> Расширение/Наследование

```css
%extend-example{
    display: inline-block; 
    color: papayawhip; 
    border: 1px dotted gray; 
    width: $content-width; 
}
```

```css
@extend %extend-example; 
```

### ```@mixin(){}```

```css
/* для динамического, чтоб не было дублирования */ 
@mixin my-mixin($height, $color){
    @extend %extend-example;
    color: $color; 
    height: $height; 
}
```
```css
@include my-mixin($height, $color);
```

<details>
<summary>@mixin flexible(){} </summary>

```css
@mixin flexible () {
    display: flex;
    justify-content: center;
    align-items: center;
  }

.centered-elements {
    @include flexible ();
    border: 1px solid gray;
  }
```

</details>

<details>
<summary> Пример работы с несколькими браузерами </summary>


```css
@mixin border-radius($radius) {        // Префиксы для:
    -webkit-border-radius: $radius;    // Chrome и Safari
       -moz-border-radius: $radius;    // Firefox
        -ms-border-radius: $radius;    // Internet Explorer
         -o-border-radius: $radius;    // Opera
            border-radius: $radius;    // Стандартный CSS
  }
// Пример использования миксина border-radius после его создания
.box { 
@include border-radius(10px); }
```

</details>

<details>
<summary> Кнопки, у которой будет меняться фон в зависимости от её ширины </summary>

```css
@mixin button-color ($height, $width) {
    @if (($height < $width) and ($width >= 35px)) {
        background-color: blue;
    } @else {
        background-color: green;
    }
}

.button {
    @include button-color(20px, 30px)
}
```

</details>

### вложенность

```css
@import './common/_reset'; 
@import './common/_variables';
@import './common/_extends'; 
@import './common/_mixins'; 

.body{
    &--red{
        background-color: red; 
    }

    &__div{
        @extend %extend-example; 
       
        &--green{
            background-color: green;
            @include my-mixin($height, $color); 
        }
    }
}
```

### ветвления ```@if```

```html
<button class="btn btn__default">Test</button>
```

```css
@mixin btn($type:false){

    @if($type == 'success'){
        background-color: green; 

    } @else if($type == 'primary'){
        background-color: blue; 

    } @else if($type == 'danger'){

        background-color: red; 
    } @else {
        background-color: white; 
    }
}

.btn{
    &__primary{
        @include btn('primary'); 
    }

    &__success{
        @include btn('success'); 
    }

    &__danger{
        @include btn('danger'); 
    }

    &__default{
        @include btn(); 
    }
}
```

### lists, maps

```css
/* lists */ 
$colors: #fff, #000, #333, #ccc; 
$sizes: 12px, 14px, 16px, 18px; 

/* maps */ 
$breakpoints: (
    xxl: 1920px, 
    xl: 1280px, 
    md: 1024px, 
    sm: 767px, 
    xs: 576px
); 

$font-weights: (
    "regular": 400, 
    "medium": 500, 
    "bold": 700
); 

.example{
    font-weight: map-get($font-weights, "bold"); 
}
```

### ```@each```

```css
/* со списками */ 
$sizes: 12px, 14px, 16px, 18px; 

@each $value in $sizes {
 
    .font-#{$value} {
        font-size: $value; 
    }
}
```
```css
.font-12px {
  font-size: 12px;
}

.font-14px {
  font-size: 14px;
}

.font-16px {
  font-size: 16px;
}

.font-18px {
  font-size: 18px;
}
```

```css
 /* c map */ 
 $btn-map: (
    primary blueviolet white, 
    success palegreen black, 
    danger indianred white, 
    default white black
 ); 

 @each $name, $bg-color, $font-color in $btn-map {
    .btn.btn-#{$name}{
        background-color: $bg-color; 
        color: $font-color; 
    }
 }
```
```css
.btn.btn-primary {
  background-color: blueviolet;
  color: white;
}

.btn.btn-success {
  background-color: palegreen;
  color: black;
}

.btn.btn-danger {
  background-color: indianred;
  color: white;
}

.btn.btn-default {
  background-color: white;
  color: black;
}
```

### ```@function```

```css
 @function pow($base, $exp){
    $result: 1; 

    @for $i from 1 through $exp{
        $result: $result * $base; 
    }

   @return $result; 
 }

 .example{
    font-size: pow(2,8) * 1px; 
 }
```