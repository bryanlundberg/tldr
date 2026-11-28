# prettier

> Un formateador de código con opiniones propias para JavaScript, JSON, CSS, YAML y más.
> Más información: <https://prettier.io/docs/cli>.

- Formatea un archivo y muestra el resultado en `stdout`:

`prettier {{ruta/al/archivo}}`

- Comprueba si un archivo específico ya está formateado:

`prettier --check {{ruta/al/archivo}}`

- Ejecuta con un archivo de configuración específico:

`prettier --config {{ruta/al/archivo_de_configuración}} {{ruta/al/archivo}}`

- Formatea un archivo o directorio, reemplazando el original:

`prettier --write {{ruta/al/archivo_o_directorio}}`

- Formatea archivos o directorios de forma recursiva usando comillas simples y sin comas finales:

`prettier --single-quote --trailing-comma {{none}} --write {{ruta/al/archivo_o_directorio}}`

- Formatea archivos JavaScript y TypeScript de forma recursiva, reemplazando los originales:

`prettier --write "**/*.{js,jsx,ts,tsx}"`
