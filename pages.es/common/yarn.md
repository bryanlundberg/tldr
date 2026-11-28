# yarn

> Gestor de paquetes alternativo para JavaScript y Node.js.
> Más información: <https://yarnpkg.com/cli>.

- Instala un módulo globalmente:

`yarn global add {{nombre_paquete}}`

- Instala todas las dependencias indicadas en el archivo `package.json` (el `install` es opcional):

`yarn install`

- Instala un módulo y lo guarda como dependencia en el archivo `package.json` (añade `--dev` para guardarlo como dependencia de desarrollo):

`yarn add {{nombre_paquete}}@{{versión}}`

- Desinstala un módulo y lo elimina del archivo `package.json`:

`yarn remove {{nombre_paquete}}`

- Crea un archivo `package.json` de forma interactiva:

`yarn init`

- Identifica si un módulo es una dependencia y lista los demás módulos que dependen de él:

`yarn why {{nombre_paquete}}`
