# eslint

> Una herramienta de análisis de código (linter) para JavaScript y JSX extensible mediante plugins.
> Más información: <https://eslint.org/docs/latest/use/command-line-interface>.

- Crea el archivo de configuración de ESLint:

`eslint --init`

- Analiza uno o más archivos:

`eslint {{ruta/al/archivo1.js ruta/al/archivo2.js ...}}`

- Corrige los problemas detectados:

`eslint --fix`

- Analiza usando el archivo de configuración especificado:

`eslint {{[-c|--config]}} {{ruta/al/archivo_de_configuración}} {{ruta/al/archivo1.js ruta/al/archivo2.js ...}}`
