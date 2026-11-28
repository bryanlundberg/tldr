# bun

> Entorno de ejecución y conjunto de herramientas para JavaScript.
> Incluye un empaquetador, un ejecutor de pruebas y un gestor de paquetes.
> Más información: <https://bun.com/docs>.

- Crea un nuevo proyecto de Bun en el directorio actual:

`bun init`

- Ejecuta un archivo JavaScript o un script de `package.json`:

`bun run {{ruta/al/archivo|nombre_script}}`

- Ejecuta las pruebas unitarias:

`bun test`

- Descarga e instala todos los paquetes listados como dependencias en `package.json`:

`bun {{[i|install]}}`

- Añade una dependencia a `package.json`:

`bun {{[a|add]}} {{nombre_paquete}}`

- Elimina una dependencia de `package.json`:

`bun {{[rm|remove]}} {{nombre_paquete}}`

- Inicia una REPL (intérprete de comandos interactivo):

`bun repl`

- Actualiza Bun a la última versión:

`bun upgrade`
