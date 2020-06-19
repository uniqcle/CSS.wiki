## Text
(подчеркивание, выравнивание, красная строка)


### Underline
(подчеркивание, сверху черта, перечеркивание).  
```css
P
{
Text-decoration: none | underline | overline | linethrough;
}
```
### Alignment
```css  
p
{
text-align: center | left | right | justify;  //justify – по всей ширине
}
```
### Red Line
```css
p
{
Text-indent: 20px;   // текстовый отступ
}
```

### Line Height, Spacing

Межстрочный интервал
```line-height: normal | 2; множитель от текущего размера шрифта```

Интервал между словами
```Word-spacing: 20px;``` 

Межбуквенный интервал
```Letter-spacing: 5px;``` 

### Letter Case
```css
text-transform: lowercase, uppercase, capitalize (каждая первая буква отображается большой;  
```

### Text Shadow.  
```css
text-shadow: 5px 5px 5px black;
```

### Word-wrap. 

Применяется в случаях, когда текст не умещается в свой контейнер и выходит за его границу.
```css
normal 	Значение по умолчанию. Слова разрываются только по правилам, принятым в языке.
break-word 	Разрыв слов и перенос на следующую строку происходит в месте границы контейнера.
initial 	Устанавливает значение свойства в значение по умолчанию.
inherit 	Наследует значение свойства от родительского элемента.
```