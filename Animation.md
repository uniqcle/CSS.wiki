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
  - [```animation-name```]()
  - [```animation-duration```]()
  - [```animation-timing-function```]()
  - [```animation-delay```]()
  - [```animation-iteration-count```]()
  - [```animation-direction```]()
  - [```animation-fill-mode```]()
  - [```animation-play-state```]()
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


#### ```animation-name```

```css
/* Single animation */
animation-name: none;
animation-name: test_05;
animation-name: -specific;

/* Multiple animations */
animation-name: test1;
animation-name: test1, animation4;
```

#### shorthand ```animation```

короткая запись для ```animation-name```, ```animation-duration```, ```animation-timing-function```, ```animation-delay```, ```animation-iteration-count```, ```animation-direction```, ```animation-fill-mode``` и ```animation-play-state```.

```css
/* @keyframes duration | timing-function | delay |
   iteration-count | direction | fill-mode | play-state | name */
  animation: 3s ease-in 1s 2 reverse both paused slidein;

/* @keyframes duration | timing-function | delay | name */
  animation: 3s linear 1s slidein;

/* @keyframes duration | name */
  animation: 3s slidein;
```