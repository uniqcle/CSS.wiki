* ```transform:```  
  - ```translate(x,y)```
  - [```rotation(value)```](https://github.com/uniqcle/CSS/wiki/Animation#rotatevalue) 
  - [```scale(value)```](https://github.com/uniqcle/CSS/wiki/Animation#rotatevalue) 
  - [```skew(x,y)```](https://github.com/uniqcle/CSS/wiki/Animation#skewxy) 
* ```transition```
  - ```transition-delay```
  - ```transition-duration```
  - ```transition-property```
  - ```transition-timing-function```
  - ```shorthand transition```

* ```animation```

#### ```transform:translate()``` 

[transform in action](https://codepen.io/nazarelen/pen/EaNbLX)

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