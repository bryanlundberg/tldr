# tsc

> Compilador de TypeScript.
> Más información: <https://www.typescriptlang.org/docs/handbook/compiler-options.html>.

- Inicializa un proyecto de TypeScript:

`tsc --init`

- Compila un archivo TypeScript en un archivo JavaScript con el mismo nombre:

`tsc {{ruta/al/archivo.ts}}`

- Compila un archivo TypeScript a JavaScript usando una sintaxis de destino específica (por defecto es `ES3`):

`tsc {{[-t|--target]}} {{ES5|ES2015|ES2016|ES2017|ES2018|ESNEXT|...}} {{ruta/al/archivo.ts}}`

- Compila un archivo TypeScript en un archivo JavaScript con un nombre personalizado:

`tsc --outFile {{ruta/al/archivo_de_salida.js}} {{ruta/al/archivo_de_entrada.ts}}`

- Compila todos los archivos `.ts` de un proyecto de TypeScript definido en un archivo `tsconfig.json` (`--build` se puede omitir para compilar el proyecto del directorio de trabajo actual):

`tsc {{[-b|--build]}} {{ruta/al/tsconfig.json}}`

- Ejecuta el compilador usando opciones y argumentos de línea de comandos leídos de un archivo de texto:

`tsc @{{args.txt}}`

- Comprueba los tipos de varios archivos JavaScript y muestra solo los errores:

`tsc --allowJs --checkJs --noEmit {{src/**/*.js}}`

- Ejecuta el compilador en modo observación, que vuelve a compilar el código automáticamente cuando cambia:

`tsc {{[-w|--watch]}}`
