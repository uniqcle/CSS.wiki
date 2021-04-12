#### [```transform:```](https://github.com/uniqcle/CSS/wiki/Animation#transform)  
  - [```translate(x,y)```](https://github.com/uniqcle/CSS/wiki/Animation#transformtranslate)
  - [```rotation(value)```](https://github.com/uniqcle/CSS/wiki/Animation#rotatevalue) 
  - [```scale(value)```](https://github.com/uniqcle/CSS/wiki/Animation#rotatevalue) 
  - [```skew(x,y)```](https://github.com/uniqcle/CSS/wiki/Animation#skewxy) 

#### [```transition:```](https://github.com/uniqcle/CSS/wiki/Animation#transition)
  - [```transition-property```](https://github.com/uniqcle/CSS/wiki/Animation#transition-property)
  - ```transition-delay```
  - [```transition-duration```](https://github.com/uniqcle/CSS/wiki/Animation#transition-duration)
  - [```transition-timing-function```](https://github.com/uniqcle/CSS/wiki/Animation#transition-timing-function)
  - shorthand [```transition```](https://github.com/uniqcle/CSS/wiki/Animation#shorthand-transition)


#### [```animation```](https://github.com/uniqcle/CSS/wiki/Animation#animation)
  - [shorthand ```animation```](https://github.com/uniqcle/CSS/wiki/Animation#shorthand-animation)

### transform

#### ```transform:translate()``` 

```https://html5book.ru/css3-transform/```

> сдвиг по горизонтали/вертикали

```css
-webkit-transform: translate(200px, 50px);  /* Chrome, Safari, Opera */
 -moz-transform: translate(200px, 50px);  /* Firefox */
   -ms-transform: translate(200px, 50px);  /* IE 9 */
     transform: translate(200px, 50px);  /* Standard syntax */  

/* transform:translateX(value) */
```


#### ```transform: rotate(value)```

> поворот по часовой стрелке

```css
-webkit-transform: rotate(30deg);  /* Chrome, Safari, Opera */
 -moz-transform: rotate(30deg);  /* Firefox */
   -ms-transform: rotate(30deg);  /* IE 9 */
     transform: rotate(30deg);  /* Standard syntax */ 
```

#### ```transform: scale()```

> уменьшение/увеличение масштаба

```css
-webkit-transform: scale(1.5);  /* Chrome, Safari, Opera */
 -moz-transform: scale(1.5);  /* Firefox */
   -ms-transform: scale(1.5);  /* IE 9 */
     transform: scale(1.5);  /* Modern Browsers */   
```

#### ```skew(x,y)```

> Наклон блока

```css
-webkit-transform: skew(-40deg, 15deg);  /* Chrome, Safari, Opera */
 -moz-transform: skew(-40deg, 15deg);  /* Firefox */
   -ms-transform: skew(-40deg, 15deg);  /* IE 9 */
     transform: skew(-40deg, 15deg);  /* Modern Browsers */  
``` 

### ```transition```

```https://html5book.ru/css3-transition/```

Смена свойств происходит при наступлении определенного события, которое описывается соответствующим псевдоклассом. Чаще всего используется псевдокласс ```:hover```

```css
button{
    ...
    transform: translateX(-500%); 
    transition-property: transform, background-color; 
    transition-duration: 1s; 
    transition-timing-function: linear;
}

button.active{
    transform: translateX(-100%); 
    background-color: orange; 
}
```
```js
const btn = document.getElementById("btn"); 

btn.addEventListener('click', ()=> {
    btn.classList.toggle('active')
})
```


#### ```transition-property```

> Содержит название CSS-свойств, к которым будет применен эффект перехода.

```css
div {
width: 100px;
transition-property: width, orange;
}
div:hover {
width: 300px;
color: orange; 
}
```

#### ```transition-duration```

> Длительность перехода. Время перехода указывается в секундах или миллисекундах, например, 2s или 5ms.

```css
button{
    ...
    transform: translateX(-500%); 
    transition-property: transform, background-color; 
    transition-duration: 0.2s; 
}

button:hover{
    transform: translateX(-100%); 
    background-color: orange; 
}
```

> Своя скорость для каждого свойства 

```css
transition-property: color, background-color, letter-spacing;
transition-duration: 1s, .5s, 2s;
```

#### ```transition-timing-function```

> функция перехода

```css
transition-timing-function: ease | ease-in | ease-out | ease-in-out | linear |  step-start | step-end | steps | cubic-bezier
```

```https://codepen.io/nazarelen/pen/JobJNy```  ```https://easings.net/```


#### Shorthand ```transition```

```transition: transition-property transition-duration transition-timing-function transition-delay;```

> by default

```css
div {transition: all 1s ease 0s;}
```

> some properties 

```css
div {transition: background 0.3s ease, color 0.2s linear;}

/* or */ 

div {
transition-property: height, width, background-color;
transition-duration: 3s;
transition-timing-function: ease-in, ease, linear;
}
```

#### ```animation```

```https://html5book.ru/css3-animation/```
```https://www.tutorialrepublic.com/css-tutorial/css3-animations.php```

```css
.element {
  height: 250px;
  width: 250px;
  margin: 0 auto;
  background-color: red;
  animation-name: stretch;
  animation-duration: 1.5s; 
  animation-timing-function: ease-out; 
  animation-delay: 0;
  animation-direction: alternate;
  animation-iteration-count: infinite;
  animation-fill-mode: none;
  animation-play-state: running;
}


@keyframes stretch {
  0% {
    transform: scale(.3);
    background-color: red;
    border-radius: 100%;
  }
  50% {
    background-color: orange;
  }
  100% {
    transform: scale(1.5);
    background-color: yellow;
  }
}
```

<details>
<summary> Multiple animations </summary> 

```js
div {
  width: 100px;
  height: 100px;
  background-color: red;
  animation : 
    example 10s ease infinite alternate, 
    test 15s linear infinite alternate;
    
}

@keyframes example {
  0%   {background-color: red;}
  25%  {background-color: yellow;}
  50%  {background-color: blue;}
  100% {background-color: green;}
}

@keyframes test {
  0%   {background-color: black;}
  25%  {background-color: orange;}
  50%  {background-color: black;}
  100% {background-color: green;}
}
```

</details> 


#### shorthand ```animation```

```css
/* @keyframes duration | timing-function | delay | iteration-count | direction | fill-mode | play-state | name */
  animation: 3s ease-in 1s 2 reverse both paused slidein;

/* @keyframes duration | timing-function | delay | name */
  animation: 3s linear 1s slidein;

/* @keyframes duration | name */
  animation: 3s slidein;
```

<details>
<summary> animation-duration </summary> 

Задаёт время в секундах или миллисекундах, сколько должен длиться один цикл анимации. По умолчанию значение равно 0s, это означает, что никакой анимации нет.

Можно указать несколько значений, перечисляя их через запятую. Отрицательные значения и значения без указания единиц времени (s или ms) недопустимы и будут игнорироваться.

</details>

<details>
<summary> animation-timing-function </summary> 

```css
/* Keyword values */
animation-timing-function: ease;
animation-timing-function: ease-in;
animation-timing-function: ease-out;
animation-timing-function: ease-in-out;
animation-timing-function: linear;
animation-timing-function: step-start;
animation-timing-function: step-end;

/* Function values */
animation-timing-function: cubic-bezier(0.1, 0.7, 1.0, 0.1);
animation-timing-function: steps(4, end);

/* Steps Function keywords */
animation-timing-function: steps(4, jump-start);
animation-timing-function: steps(10, jump-end);
animation-timing-function: steps(20, jump-none);
animation-timing-function: steps(5, jump-both);
animation-timing-function: steps(6, start);
animation-timing-function: steps(8, end);

/* Multiple animations */
animation-timing-function: ease, step-start, cubic-bezier(0.1, 0.7, 1.0, 0.1);
```

</details>

<details>
<summary> animation-delay </summary> 

Определяет время задержки перед стартом анимации ```ms```. При указании отрицательного значения, анимация также начнётся непременно, но её воспроизведение начнётся не с первого ключевого кадра, а так, будто часть анимации уже была показана. Например, если вы укажете значение -1s, анимация будет начата с ключевого кадра, когда 1 секунда анимации уже была воспроизведена.

</details>

<details>
<summary> animation-iteration-count </summary> 

определяет сколько раз будет проигрываться анимационный цикл, перед тем как остановиться.

</details>

<details>
<summary> animation-direction </summary> 

Определяет, должна ли анимация воспроизводиться вперёд, назад или переменно вперёд и назад.

```css
/* Одиночная анимация */
animation-direction: normal;  
animation-direction: reverse; 
animation-direction: alternate;
animation-direction: alternate-reverse;

/* Несколько анимаций */
animation-direction: normal, reverse;
animation-direction: alternate, reverse, normal;
```

```normal```
Анимация проигрывается вперёд каждую итерацию, то есть, когда анимация заканчивается, она сразу сбрасывается в начальное положение и снова проигрывается. Это значение по умолчанию.

```reverse```
Анимация проигрывается наоборот, с последнего положения до первого и потом снова сбрасывается в конечное положение и снова проигрывается.

```alternate```
Анимация меняет направление в каждом цикле, то есть в первом цикле она начинает с начального положения, доходит до конечного, а во втором цикле продолжает с конечного и доходит до начального и так далее, в зависимости от количества циклов анимации ```animation-iteration-count```.

```alternate-reverse```
Анимация начинает проигрываться с конечного положения и доходит до начального, а в следующем цикле продолжая с начального переходит в конечное, в зависимости от количества итераций анимации ```animation-iteration-count```.

</details>

<details>
<summary> animation-fill-mode </summary> 

определяет, как нужно применять стили к объекту анимации до и после её выполнения.

```css
animation-fill-mode: none;
animation-fill-mode: forwards;
animation-fill-mode: backwards;
animation-fill-mode: both;

/* Несколько значений могут быть заданы через запятую. */
/* Каждое значение соответствует для анимации в animation-name. */
animation-fill-mode: none, backwards;
animation-fill-mode: both, forwards, none;
```

</details>

<details>
<summary> animation-play-state </summary> 

определяет состояние анимации, паузы или проигрыша. Это можно использовать, чтобы определить текущее состояние анимации, например, в скриптах.

Если возобновить приостановленную анимацию, то она запустит её с того места, где она была поставлена на паузу, а не начнётся с начала.

```css
/* Одна анимация */
animation-play-state: running;
animation-play-state: paused;

/* Несколько анимаций */
animation-play-state: paused, running, running;
```

</details>

<details>
<summary> animation-name </summary> 

```css
/* Single animation */
animation-name: none;
animation-name: test_05;
animation-name: -specific;

/* Multiple animations */
animation-name: test1;
animation-name: test1, animation4;
```

</details>

```css
.parent:hover .active{
        animation: 1s ease 10ms 2 reverse both running stretch; 
}

@keyframes stretch{
    from {
        background-color: green; 
        transform: translateX(0%); 
    }
    to {
        background-color: red; 
        transform: translateX(100%);
    }
}
```