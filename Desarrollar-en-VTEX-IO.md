<img src="https://www.kudosestudio.com/wp-content/uploads/2017/04/logo.png" width="70">
<p align="center">
<img src="https://vtex.com/wp-content/uploads/2019/08/logo-footer.svg" width="100">
</p>

# :pushpin: Tabla de contenido

- [Getting started](#getting-started).
- [Instalación de VTEX Toolbelt](#instalaci%C3%B3n-de-vtex-toolbelt).
- [Iniciar sesión](#iniciar-sesión).
- [Creando tu propio workspace](#creando-tu-propio-workspace).
- [Abrir tu tienda](#abrir-tu-tienda).
- [Posibles errores](#errores).
  - [Error vtex.store-sitemap](#1-error-vtexstore-sitemap).
  - [Error de rutas](#2-error-de-rutas). 
- [Referencias](#closed_book-referencias).

# Getting started
Cualquier desarrollo en VTEX IO comienza con Toolbelt , nuestra CLI (interfaz de línea de comando) que le permite iniciar sesión, desarrollar nuevas aplicaciones y administrar las ya instaladas.

VTEX Toolbelt se puede instalar a través de  [npm](https://www.npmjs.com/).
Si no lo tiene instalado, puede incluirlo con [node](https://nodejs.org/):
 - [Linux](https://nodejs.org/en/download/package-manager/)
 - [Mac and Windows](https://nodejs.org/en/download/)

# Instalación de VTEX Toolbelt

Se recomienda que lo instale globalmente usando `yarn`:

```sh
yarn global add vtex
```

O, usando `npm`:

```sh
npm install -g vtex
```

Para confirmar que la instalación se realizó como se esperaba, puede ejecutar el comando `vtex`. Esto debería mostrar todos los comandos disponibles en un texto de ayuda.

# Iniciar sesión
Una vez que se instala la CLI de VTEX IO, puede iniciar sesión en su cuenta de VTEX con el siguiente comando. Esto a su vez abriría una ventana del navegador pidiéndole sus credenciales.
```sh
$ vtex login {account}
```
Se debe de remplazar **{account}** con el nombre de la cuenta VTEX en la que está trabajando. En este caso **vtex login kudosestudio** 

Cuando haya iniciado sesión, puede usar el comando **vtex whoami** para descubrir qué cuenta y espacio de trabajo está utilizando el terminal.

# Creando tu propio workspace
Cuando se usa **VTEX IO**, cualquier interacción con una cuenta ocurre en un espacio de trabajo . Cuando inicia sesión en una tienda, se encuentra automáticamente en su espacio de trabajo maestro, lo que significa que está en la versión disponible para el usuario final. Por lo tanto, recuerde siempre crear un espacio de trabajo de desarrollo utilizando el comando *vtex use* cuando quiera probar una nueva configuración.

```sh
$ vtex use {examplename}
```
<p align="center">
<img src="https://user-images.githubusercontent.com/52087100/63979000-30899300-ca8e-11e9-9d9d-234e31ac45f7.png" width="100%">
</p>

```sh
Esto cambia su Toolbelt a un workspace llamado examplename y lo crea si aún no existe.
```

# Abrir tu tienda
Después de crear su propio workspace, puede ir a su tienda accediendo a:<br>

```
https: // {workspace} - {account} .myvtex.com
```

Donde **{workspace}** es el *workspace* que acaba de crear (**examplename**) y **{account}** es el nombre de la cuenta en la que está trabajando (**kudosestudio**).
#### NOTA:
Simplemente puede ejecutar *vtex browseen* su terminal para abrir automáticamente su navegador en la ```https://{workspace}-{account}.myvtex.com.``` <br>
¡Hecho! Puede comenzar a desarrollar su tienda en **VTEX IO**.

# Errores
### 1. Error vtex.store-sitemap
Al ingresar en tu tienda, le mostrara el siguiente mensaje:
```
error: App build failed with message: The following peer dependency should be installed: vtex.store-sitemap@1.x (from app: kudosestudio.store-theme@0.1.0 -> vtex.store@2.62.0)
error: Failed to get resolved dependencies for app store-theme@0.1.0. vtex.builder-hub@0.175.4
error: Request failed with status code 500 vtex.builder-hub@0.175
```
Se soluciona instalando la dependencia strore-sitemap de la siguiente manera:
```sh
vtex install vtex.store-sitemap
```
### 2. Error de rutas
En el **store-theme** no trae por completo las rutas, así que se tiene agregar la ruta faltante en **router.js**. En este enlace encontrara las rutas por defecto del **store-theme** <br>[https://github.com/vtex-apps/store/blob/master/store/routes.json](https://github.com/vtex-apps/store/blob/master/store/routes.json)


# :closed_book: Referencias
- **[VTEX IO - Getting Started](https://help.vtex.com/tracks/vtex-io-getting-started--2qYWraccosS2ayg2kusaUo/1LSy4Gkvo4saEQa2OMqC4q)**
- **[VTEX IO Toolbelt](https://github.com/vtex/toolbelt)*