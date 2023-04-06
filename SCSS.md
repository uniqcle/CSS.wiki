> ```sass --watch sass/main.scss:css/main.css ```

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
    color: $color; 
    height: $height; 

    @extend %extend-example; 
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

### ветвления

### циклы 

### функции