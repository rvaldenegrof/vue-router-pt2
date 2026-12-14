# V8 Blog — Vue Router (parte 2)

> Blog como SPA con Vue Router, segunda entrega.

## Descripción

Segunda parte del ejercicio de **Vue Router** sobre el blog V8: se amplían las secciones y la estructura de rutas de la primera entrega.

## Stack

- Vue 2
- Vue Router
- Bootstrap
- Font Awesome
- jQuery

## Requisitos

- Node.js

## Instalación y uso

```bash
npm install
npm run serve        # desarrollo en http://localhost:8080
npm run build        # build de producción en dist/
```

## Estructura del proyecto

```
public/
    assets/
    favicon.ico
    index.html
secciones/
    Articulo.html
    Contacto.html
    Inicio.html
    NotFound.html
    Post.html
    SobreMi.html
src/
    assets/
    router/
    views/
    App.vue
    main.js
03_.pdf
babel.config.js
package-lock.json
package.json
README.md
```

## Notas

- `node_modules/` está versionado en el repositorio; conviene eliminarlo del control de versiones y añadirlo a `.gitignore`.
- La primera parte está en [`vue-router-pt1`](https://github.com/rvaldenegrof/vue-router-pt1).
