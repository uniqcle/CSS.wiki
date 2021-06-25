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

<details>
<summary> Стилизация иконок li before/after </summary>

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

> еще варик

```css
.footer-ul{
    list-style-type: none; 
    display: flex; 
    flex-direction: column;
    min-height: 250px;
}

.footer-ul li{
    position: relative; 
    margin-bottom: 30px; 
}

.footer-ul li:nth-child(1)::before{
    content: ""; 
    display: block; 
    width: 20px; 
    height: 20px; 
    box-sizing: border-box; 
    position: absolute; 
    top: 0; 
    left: -25px; 
    background-image: url('../img/skype.svg');
    background-size: contain; 
}
 
 
.footer-ul li:nth-child(2)::before{
    content: ""; 
    display: block; 
    width: 20px; 
    height: 20px; 
    box-sizing: border-box; 
    position: absolute; 
    top: 0; 
    left: -25px; 
    background-image: url('../img/icq.svg');
    background-size: contain; 
}
```

</details>
