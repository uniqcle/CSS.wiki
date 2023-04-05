```css
.grid{
  display: grid; 
  /* разбивака на колонки/ряды */ 
  grid-template-columns: minmax(10px, 100px) 1fr repeat(2, 100px); 
  /* auto-fill автозаполнение сетки, создавая переносы на новые строки*/ 
  grid-template-columns: repeat(auto-fill, minmax(100px, 1fr)); 
  /* auto-fit автозаполнение сетки, создавая переносы на новые строки, но
  так чтобы занять все доступное пространство в строке */ 
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr)); 
  grid-template-rows:  100px; 

  /* short grid-template: rows/columns; */ 
  grid-template: 200px auto / repeat(4, 150px); 
  
  /* размеры для неявной сетки */ 
  grid-auto-columns: auto; 
  grid-auto-rows: auto;
  
  /* расстояние между колонками/рядами */ 
  grid-column-gap: 5px; 
  grid-row-gap: 10px; 
  grid-gap: 10px;   
  
  grid-auto-flow: column; /* расположение колонок/рядов */ 

  /* Выравнивание ячеек внутри колонок/рядов */ 
  /* start end center stretch */ 
  justify-items: start; 
  align-items: end; 
}


/* перемещение ячеек внутри сетки */ 
.grid > div:nth-child(1){
  grid-column-start: 1; /* начинается */ 
  grid-column-end: 5;  /* заканчивается */

/* short */ 
  grid-column: 1/5; 
}

.grid > div:nth-child(2){
  grid-row-start: 2; 
  grid-row-end: 4; 
  
  grid-row: 2/4; 
}
```

```https://codepen.io/uniqcle/pen/WNaeJXK```
 

# container

<details>  
<summary>display: grid</summary>

```css
display: grid | inline-grid;
```
</details>


<details>  
<summary>grid-template</summary>

```css
grid-template: none | <grid-template-rows> / <grid-template-columns>;
```

</details>

 
<details>  
<summary>grid-template-columns</summary>

```css
grid-template-columns: 90px 50px 120px; 
grid-template-columns: 1fr 1fr 1fr; 
grid-template-columns: 3rem 25% 1fr 2fr;

/* repeat */ 
grid-template-columns: repeat(3, 1fr) | 30px repeat(3, 1fr) 30px;
grid-template-columns: repeat(4, min-content); 
grid-template-columns: repeat(4, max-content); 
grid-template-columns: repeat(auto-fill, 50%);  
grid-template-columns: repeat(auto-fill, minmax(100px, 1fr)); 

/* minmax */ 
grid-template-columns: minmax(auto, 50%) 1fr 3em;
grid-template-columns: minmax(200px, 1fr) minmax(450px, 1fr);
grid-template-columns: minmax(min-content, max-content) minmax(min-content, max-content); 

/* [name] */ 
grid-template-columns: [left-column] 1fr [center-column] 1fr [right-column] 1fr; 
```

</details>
 
<details>  
<summary> grid-template-rows </summary>

```css
grid-template-rows: 50px 100px; 
grid-template-rows: minmax(100px, auto);
grid-template-rows: repeat(4, 100px);
grid-template-rows: minmax(120px, auto) repeat(2, 100px);
```

</details> 

<details>  
<summary>grid-template-areas</summary>


```css
grid-template-columns: repeat(3, 1fr); 
grid-template-rows: repeat(3, 1fr); 
grid-template-areas: "header header header"
                      "nav main main"
                      "footer footer footer"; 
/* для item */ 
grid-area: header; 
```

</details> 

<details>  
<summary>grid-gap</summary>


```css
/* standard */
gap: <grid-row-gap> <grid-column-gap>;

/* old */
grid-gap: <grid-row-gap> <grid-column-gap>;

gap: 15px 10px;
grid-row-gap:    20px;
grid-column-gap: 5rem;
```

</details>
 

<details>  
<summary> justify-items/align-items </summary>


```justify-items``` horizontal / ```align-items``` vertical

```css
justify-items: start | end | center | stretch;
align-items: start | end | center | stretch;
``` 

</details> 



<details>  
<summary> justify-content/align-content </summary>

```css
justify-content: start | end | center | stretch | space-around | space-between | space-evenly;    
align-content: start | end | center | stretch | space-around | space-between | space-evenly;    
```

</details>

   
<details>  
<summary> grid-row/grid-column </summary>

```css
/*
  grid-column-start: <number> | <name> | span <number> | span <name> | auto;
  grid-column-end: <number> | <name> | span <number> | span <name> | auto;
  grid-row-start: <number> | <name> | span <number> | span <name> | auto;
  grid-row-end: <number> | <name> | span <number> | span <name> | auto;
*/ 

grid-column-start: 1; 
grid-column-end: -2; /* с конца */  

grid-column: 1 / -2;
grid-row: 1 / 4;
grid-column: left-column / right-column;
```

</details>

<details>  
<summary> justify-self/ align-self </summary>

```css
justify-self: start | end | center | stretch; /* horizontal */ 
align-self: start | end | center | stretch;   /* vertical */ 
```

</details>

 
<details>  
<summary>grid-area </summary>

```css
/*
.item {
  grid-area: <name> | <row-start> / <column-start> / <row-end> / <column-end>;
}
*/
.item-d {
  grid-area: header;
}
.item-d {
  grid-area: 1 / col4-start / last-line / 6;
}
```

</details> 

 
<details>  
<summary>place-self</summary>

```css
/* place-self sets both the align-self and justify-self properties in a single declaration. 
auto – The “default” alignment for the layout mode.
<align-self> / <justify-self> – The first value sets align-self, the second value justify-self. If the second value is omitted, the first value is assigned to both properties.
*/ 
.item-a {
  place-self: center;
}
.item-a {
  place-self: center stretch;
}
```

</details>

 

