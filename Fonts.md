### Подключаем 

```css
@font-face {
    src: url(путь к файлу обычного начертания);
    font-family: 'Best Font Ever';
}
@font-face {
    src: url(путь к файлу курсива);
    font-family: 'Best Font Ever';
    font-style: italic;
}
@font-face {
    src: url(путь к файлу полужирного начертания);
    font-family: 'Best Font Ever';
    font-weight: bold;
}
@font-face {
    src: url(путь к файлу полужирного курсива);
    font-family: 'Best Font Ever';
    font-style: italic;
    font-weight: bold;
}
```

### Применяем 

```css
div {
    font-family: 'Best Font Ever';
    font-weight: bold;
    font-style: italic;
}

div {
    /* Если шрифт из файла не загрузился, использовать Arial или Helvetica, 
    на крайний случай — любой шрифт без засечек в системе пользователя */
    font-family: 'Best Font Ever', 'Arial', 'Helvetica', sans-serif;
    font-weight: bold;
    font-style: italic;
}
```

> Чтобы шрифты работали во всех современных браузерах, достаточно подключить шрифты в форматах woff2 и woff. Они есть в любом архиве шрифтов для веба. Старые браузеры не умеют работать с woff2 и woff, поэтому нужно подключать альтернативные шрифты. Чтобы создать список шрифтов в разных форматах, используют  параметр format. Браузер прочитает такой список и выберет первый найденный шрифт, с которым умеет работать.

```css
@font-face {
    src: url(путь к файлу.woff2) format('woff2'),
         url(путь к файлу.woff) format('woff'),
         url(путь к файлу.ttf) format('truetype'),
         url(путь к файлу.eot) format('eot');
}
```

### Short Record
```css
p
{
font-style: Italic; 
font-weight: bold; // normal | bold | 100-900; //насыщенность шрифта. По умолчанию 400 – normal, 700 - полужирный
font-size: 18px; 
font-family: Tahoma; 
 
/* или */ 
font: [font-style] [font-weight] [font-size] [line-height][font-family]; 
}
```
 
 