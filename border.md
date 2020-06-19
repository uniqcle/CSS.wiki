## Border

### Short Record
```css
Border:  [border-width] [border-style] [border-color];  // для всех четырех сторон
Border-top: [border-width] [border-style] [border-color];
Border-bottom: [border-width] [border-style] [border-color];
Border-left: [border-width] [border-style] [border-color];
Border-right: [border-width] [border-style] [border-color];
```

### Border-width
```css 
//если только border – для всех 4-х сторон
Border-width: 2px;  //толщина рамки

//только верхнюю рамку
Border-top-width: 2px;  //толщина рамки

//для нижней рамки
Border-bottom-width: 2px;  //толщина рамки
```

### Border-style
```css
Border-style: dotted (точечная) | dashed (пунктирная) | solid | double | groove | ridge | insert | outset; 
Border-top-style: dotted (точечная) | dashed (пунктирная) | solid | double | groove | ridge | insert | outset; 
Border-bottom-style: dotted (точечная) | dashed (пунктирная) | solid | double | groove | ridge | insert | outset; 
```

### Border-color

```css
Border-color: #B34EE9; 
Border-top-color: #B34EE9; 
Border-bottom-color: #B34EE9; 
```

### Border-radius

```css
Border-radius: 4px; 

Border-radius: 40px 20px 40px 5px;  левый верхний, правый верхний, нижний правый, левый нижний. 

border-top-right-radius: 20px;
border-bottom-right-radius: 20px;
```


Outline: 1px solid black;  - задает контур блока
