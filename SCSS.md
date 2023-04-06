> ```sass --watch sass/main.scss:css/main.css ```

```
sass
 - common
 - components
main.scss
```

```css
/* variables */ 
$content-width: 1250px; 
$color: orange; 
$height: 250px; 
```

> ```%extend{}```

```css
 
%extend-example{
    display: inline-block; 
    color: papayawhip; 
    border: 1px dotted gray; 
    width: $content-width; 
}
```

> ```@mixin(){}```


```css
@mixin my-mixin($height, $color){
    color: $color; 
    height: $height; 

    @extend 
}
```

```css
/* @mixin */ 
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

> Пример работы с несколькими браузерами

```css
@mixin border-radius($radius) {        // Префиксы для:
    -webkit-border-radius: $radius;    // Chrome и Safari
       -moz-border-radius: $radius;    // Firefox
        -ms-border-radius: $radius;    // Internet Explorer
         -o-border-radius: $radius;    // Opera
            border-radius: $radius;    // Стандартный CSS
  }
// Пример использования миксина border-radius после его создания
.box { @include border-radius(10px); }
```

> кнопки, у которой будет меняться фон в зависимости от её ширины.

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