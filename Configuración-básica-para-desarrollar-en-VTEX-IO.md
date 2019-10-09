<p align="center">
<img src="https://vtex.com/wp-content/uploads/2019/08/logo-footer.svg" width="100">.
</p>

# Getting started
Cualquier desarrollo en VTEX IO comienza con Toolbelt , nuestra CLI (interfaz de línea de comando) que le permite iniciar sesión, desarrollar nuevas aplicaciones y administrar las ya instaladas.

VTEX Toolbelt se puede instalar a través de  [npm](https://www.npmjs.com/).
Si no lo tiene instalado, puede incluirlo con [node](https://nodejs.org/):
 - [Linux](https://nodejs.org/en/download/package-manager/)
 - [Mac and Windows](https://nodejs.org/en/download/)

## Instalacion de VTEX Toolbelt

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

### INFORMACIÓN
- **[VTEX IO Toolbelt](https://github.com/vtex/toolbelt)**