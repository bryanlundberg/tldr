# pnpm

> Gestor de paquetes para Node.js rápido y eficiente en el uso del espacio en disco.
> Gestiona proyectos Node.js y sus dependencias de módulos.
> Más información: <https://pnpm.io/pnpm-cli>.

- Crea un archivo `package.json`:

`pnpm init`

- Descarga todos los paquetes listados como dependencias en `package.json`:

`pnpm {{[i|install]}}`

- Descarga una versión específica de un paquete y lo añade a la lista de dependencias en `package.json`:

`pnpm add {{nombre_paquete}}@{{versión}}`

- Descarga un paquete y lo añade a la lista de dependencias de desarrollo en `package.json`:

`pnpm add {{nombre_paquete}} {{[-D|--save-dev]}}`

- Descarga un paquete y lo instala globalmente:

`pnpm add {{nombre_paquete}} {{[-g|--global]}}`

- Desinstala un paquete y lo elimina de la lista de dependencias en `package.json`:

`pnpm {{[rm|remove]}} {{nombre_paquete}}`

- Muestra un árbol de los módulos instalados localmente:

`pnpm {{[ls|list]}}`

- Lista los módulos de primer nivel instalados globalmente:

`pnpm {{[ls|list]}} {{[-g|--global]}} --depth {{0}}`
