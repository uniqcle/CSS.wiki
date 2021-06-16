### Short List
```css
list-style:  [list-style-type] [list-style-position] [list-style-image]; 
```

### list-style-type
```css
list-style-type: none | 

Маркированный список  |

circle     Маркер в виде кружка.
disc    Маркер в виде точки.
square    Маркер в виде квадрата.

Нумерованный список

armenian    Традиционная армянская нумерация.
decimal    Арабские числа (1, 2, 3, 4,...).
decimal-leading-zero    Арабские числа с нулем впереди для цифр меньше десяти (01, 02, 03,...).
georgian    Традиционная грузинская нумерация.
lower-alpha    Строчные латинские буквы (a, b, c, d,...).
lower-greek     Строчные греческие буквы (α, β, γ, δ,...).
lower-latin    Это значение аналогично lower-alpha.
lower-roman    Римские числа в нижнем регистре (i, ii, iii, iv, v,...).
upper-alpha    Заглавные латинские буквы (A, B, C, D,...).
upper-latin    Это значение аналогично upper-alpha.
upper-roman    Римские числа в верхнем регистре (I, II, III, IV, V,...).
none    Отменяет маркеры для списка.
inherit    Наследует значение родителя.
```

### List-style-position

```css
List-style-position:  outside | inside; 
```

### List-style-image

```css
List-style-image: url ("../image/arrow.png"); 
```

```css
.page-header-list li{
    margin-bottom: 10px; 
    position: relative; 
    padding: 0 0 0 20px; 
    box-sizing: border-box;
}

.page-header-list li::before{
    content: ""; 
    display: block; 
    width: 16px; 
    height: 13px; 
    box-sizing: border-box;
    position: absolute; 
    top: 5px; 
    left: 0; 
    background-image: url('../img/Vector.svg');
    background-size: contain; 
}
```
