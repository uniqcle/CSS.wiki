### Parent

```css
display: flex/inline-flex;
```
```css
flex-direction: row/column/row-reverse/column-reverse; /* Выравнивание по горизонтали */ 
```
```css
flex-wrap: nowrap/wrap/wrap-reverse/inherit/initial; /* Перенос блоков на новый ряд. */
```
```css
flex-flow: flex-direction / flex-wrap;
```

### Свойство ```justify-content```, выравнивание вдоль главной оси

Вместо «горизонтального» выравнивания во флексбоксе используется свойство для распределения элементов вдоль главной оси — ```justify-content```. Это свойство задаётся для флекс-контейнера.

Его значением по умолчанию является ```flex-start```. При этом значении элементы располагаются у начала главной оси.

Чтобы элементы располагались по центру главной оси, нужно задать для ```justify-content``` значение ```center```.

```css
/* vertical */ 
justify-content: center/flex-start/flex-end/space-around/space-between;
```

```css
/* horizontal */ 
align-items: center/flex-start/flex-end/center/stretch; 
```
```css
align-content: flex-start/flex-end/center/stretch/space-around/space-between; 
```
Растягивание. Работает также как ```justify-content```, только по вертикали. 

Свойство выравнивает строки flex-элементов по вертикали во flex-контейнере, позволяя управлять свободным пространством.

Свойство работает только в случае, если разрешен перенос строк и указано направление ```flex-flow: row/row-reverse/column/column-reverse wrap/wrap-reverse;``` и высота flex-контейнера. Не наследуется.

### Child

```css
order: int; 
```
```css
flex-grow: int; flex-grow:0 | 1; /* т.е относятся как 1 к 1.  Flex-grow:2;  элемент будет в 2 раза больше */
```
```css
flex-shrink: int (default 1); 
```
Регулирует, как элементы будут уменьшаться, если им не хватает места.  Работает только если для элемента задана ширина с помощью свойства ```flex-basis``` или ```width```. Свойство не наследуется.  
число 	Положительное целое или дробное число, устанавливающее коэффициент уменьшения flex-элемента. Значение по умолчанию 1.
```css
flex-basis: auto | 30px | 50px;  // Желаемый размер, чтобы не сжимались до совсем маленьких размеров. Ширина элемента задается в px, %, em и других единицах измерения.
```
```css
flex: none/flex-grow flex-shrink flex-basis; 
```
```css
align-self: center/flex-start/flex-end/stretch; 
```
