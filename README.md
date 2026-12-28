# Modulo Cloud - Laboratorio
## Básico
**1.- Desplegar en Githu Pages de forma manual: **✅
- Tenemos un repo en Github.
- Queremos desplegar una app.
- Realizar el despliegue manual.

## PASOS SEGUIDOS
### GITHUB + GH-PAGES (manual) ###
1.- Crear repositorio nuevo (publico para que sea gratis) en Github.
https://github.com/xaxoBye/master-frontend-lemoncode-laboratorio-08modulo-cloud-gh-pages-manual

Poweshell: 
* git init
* git remote add origin git@xaxoBye...
* git commit -m "init commit"
* git push -u origin main

Tenemos la aplicación con todo el código en Github.

2.1- Creamos una rama nueva llamada "gh-pages" 

Powershell: (**git switch -c gh-pages**)

![captura](./src/docs/basico-1/basico-1-captura-01.png)

2.2- Hacemos el bundle de la aplicación.

Powershell:  (**npm run build**)

![captura](./src/docs/basico-1/basico-1-captura-02.png)

2.3-Sólo el bundle. Se elimina el código fuente de la rama gh-pages.
    Allí sólo viven los ficheros estáticos.

![captura](./src/docs/basico-1/basico-1-captura-03.png)

![captura](./src/docs/basico-1/basico-1-captura-04.png)

Se saca fuera de la carpeta **dir** la carpeta **assets** y el fichero **index.html**. Se borra la carpeta **dist**

![captura](./src/docs/basico-1/basico-1-captura-05.png)

![captura](./src/docs/basico-1/basico-1-captura-06.png)

2.4- Actualizar el GitHub con la nueva rama **gh-pages**
Powershell:
* git status
* git add .
* git commit -m "update gh-pages"
* git push -u origin gh-pages

![captura](./src/docs/basico-1/basico-1-captura-09.png)


Despliegue realizado.

![captura](./src/docs/basico-1/basico-1-captura-11.png)

2.5- Github:
*   Clicar en pestaña [Actions]

Se genera automaticamente un flujo

![captura](./src/docs/basico-1/basico-1-captura-12.png)

**RESULTADO**
https://xaxobye.github.io/master-frontend-lemoncode-laboratorio-08modulo-cloud-gh-pages-manual/

2.5.b- El navegador da una nota que dice no encuentra el recurso.

* Request URL: https://xaxobye.github.io/assets/index-BqbRwgzH.js
* Request Method: GET
* Status Code: 🔴 404 Not Found

Se salta el nombre del repositorio antes de la carpeta /assets/

**2.- Automatizar el proceso de despliegue:** ✅
- Ejercicio, se dispare un flujo de build y despliegue.
- Usar Github Actions para esto.

**SOLUCIONES**

**A** Se modifica el index.html y se le añade un **punto** al principio de la ruta. Haciendo una ruta relativa.
* script type="module" crossorigin src="./assets/index-BOHweB1N.js"
* link rel="modulepreload" crossorigin href="./assets/rolldown-runtime-hePW80VL.js"

**B** Configurar Vite.
* Archivo vite.config.ts

```ts
export default defineConfig({

  base: './',
```

* Archivo src/core/router/router.ts

Importar **createHashHistory**

```ts
import { createRouter,  createHashHistory } from '@tanstack/react-router';

const history = createHashHistory();

export const router = createRouter({
  routeTree,
  history,
});
```
* Volvemos hacer un **npm run build**
* Cambiamos de rama a gh-pages
* Borramos la carpeta anterior assets y al archivo index.html
* Sacamos los archivos de la carpeta **dist** a la raiz como antes.
* Se vuelve hacer un git add . un commit y un push

Se ha ejecutado un segundo fujo en actions.

![captura](./src/docs/basico-1/basico-1-captura-16.png)
![captura](./src/docs/basico-1/basico-1-captura-17.png)
![captura](./src/docs/basico-1/basico-1-captura-18.png)
![captura](./src/docs/basico-1/basico-1-captura-19.png)







