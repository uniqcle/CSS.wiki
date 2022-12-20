### container 

* short [```grid-template```]() 
  - [```grid-template-columns```]()
  - [```grid-template-rows```]()

### items
* 

### container


```css
display: grid | inline-grid;
```

s/grid-template-column```

###  ```grid-template```

```css
grid-template: none | <grid-template-rows> / <grid-template-columns>;
```

###  ```grid-template-columns```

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
 
```

```css
/* grid-template-rows*/
grid-template-rows: 50px 100px; 
grid-template-rows: minmax(100px, auto);
grid-template-rows: repeat(4, 100px);
grid-template-rows: minmax(120px, auto) repeat(2, 100px);



#### ```grid-gap```

```css
/* standard */
gap: <grid-row-gap> <grid-column-gap>;

/* old */
grid-gap: <grid-row-gap> <grid-column-gap>;

.container {
  grid-template-columns: 100px 50px 100px;
  grid-template-rows: 80px auto 80px; 
  gap: 15px 10px;
}

grid-row-gap:    20px;
grid-column-gap: 5rem;

/* grid-gap is shorthand for grid-row-gap and grid-column-gap. */
/* If two values are specified, the first represents grid-row-gap and the second grid-column-gap. */
grid-gap: 100px 1em 
```

#### ```justify-items``` horizontal / ```align-items``` vertical

```css
.container {
  justify-items: start | end | center | stretch;
}
.container {
  align-items: start | end | center | stretch;
}
```

#### ```place-items```

```css
/* <align-items> / <justify-items> */ 
```

#### ```justify-content``` / ```align-content``` 
```css
.container {
  justify-content: start | end | center | stretch | space-around | space-between | space-evenly;    
}
.container {
  align-content: start | end | center | stretch | space-around | space-between | space-evenly;    
}
```

#### ```place-content```

```css
/* <align-content> / <justify-content> */ 
```

### items

#### ```grid-row/grid-column```

```css
/*
  grid-column-start: <number> | <name> | span <number> | span <name> | auto;
  grid-column-end: <number> | <name> | span <number> | span <name> | auto;
  grid-row-start: <number> | <name> | span <number> | span <name> | auto;
  grid-row-end: <number> | <name> | span <number> | span <name> | auto;
*/ 
.item{
  grid-column-start: 1;
  grid-column-end: span col4-start;
  grid-row-start: 2;
  grid-row-end: span 2;
}

/* Shorthand for grid-column-start + grid-column-end, and grid-row-start + grid-row-end, respectively.
  grid-column: <start-line> / <end-line> | <start-line> / span <value>;
  grid-row: <start-line> / <end-line> | <start-line> / span <value>;
*/ 
.item {
  grid-column: 2 / 4;
  grid-row: 1 / 4;
}
```

#### ```grid-area```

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

#### ```justify-self``` horizontal / ```align-self``` vertical

```css
/* justify-self aligns a grid item inside a cell along the inline (row) axis */
.item {
  justify-self: start | end | center | stretch;
}

/* align-self aligns a grid item inside a cell along the block (column) axis */
.item {
  align-self: start | end | center | stretch;
}
```

#### ```place-self```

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
