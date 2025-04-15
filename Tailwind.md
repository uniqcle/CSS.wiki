
```js
// инициализация проекта 
npm init or 
npm create vite@latest . --template vanilla
```

```js
// добавление пакетов
npm install tailwindcss @tailwindcss/vite @tailwindcss/cli
```


> ```vite.config.js```

```js
import { defineConfig } from "vite";
 

export default defineConfig({
  server: {
    port: 3000,
    open: true,
  },
  plugins: [],
  root: "src", // Указываем, что корневая директория — src
  build: {
    outDir:  "dist", // Указываем, куда будут помещаться собранные файлы
    emptyOutDir: true, // Очищаем папку dist перед сборкой
    rollupOptions: {
      input:   "./src/index.html", // Указываем точку входа
    },
  },
});
```


> /src/css/input.css

```js
@import "tailwindcss";
```

> ```package.json```

```js
{
  "name": "tailwind",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "tailwind": "npx @tailwindcss/cli -i ./src/css/input.css -o ./src/css/output.css --watch"
  },
  "devDependencies": {
    "vite": "^6.2.0"
  },
  "dependencies": {
    "@tailwindcss/cli": "^4.1.4",
    "@tailwindcss/vite": "^4.1.4",
    "tailwindcss": "^4.1.4"
  }
}
```

```
npm run tailwind
npm run dev
npm run build
```

```
https://github.com/uniqcle/tailwind-vanilla
```