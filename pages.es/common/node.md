# node

> Plataforma de JavaScript del lado del servidor (Node.js).
> Más información: <https://nodejs.org/docs/latest/api/cli.html#options>.

- Ejecuta un archivo JavaScript:

`node {{ruta/al/archivo}}`

- Inicia una REPL (intérprete de comandos interactivo):

`node`

- Ejecuta el archivo especificado y reinicia el proceso cuando cambia un archivo importado (requiere Node.js 18.11 o superior):

`node --watch {{ruta/al/archivo}}`

- Evalúa código JavaScript pasándolo como argumento:

`node {{[-e|--eval]}} "{{código}}"`

- Evalúa e imprime el resultado, útil para mostrar las versiones de las dependencias de node:

`node {{[-p|--print]}} "process.versions"`

- Activa el inspector y pausa la ejecución hasta que se conecte un depurador, una vez analizado todo el código fuente:

`node --no-lazy --inspect-brk {{ruta/al/archivo}}`
