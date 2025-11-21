# Albuaves

Albuaves es un pequeño proyecto mascota ( *pet-project* ), que pretende de una manera sencilla plantear todas las partes implicadas en una Solución Software basada en la arquitectura *Cliente-Servidor*.

Por una parte tendremos una base de datos en `SQLite` que editaremos de manera sencilla con `sqlitebrowser` y que usaremos como persistencia en el lado del servidor.

Serviremos una API Rest, programada en PHP, por ahora se plantea con dos únicas
funciones: Listar todas las aves y listarlas por Id de la Ave


## Software Requerido

* sqlitebrowser
* php-sqlite3
* java

### Comandos para la instalación en máquinas de desarrollo

```bash

sudo apt update
sudo apt install sqlitebrowser php-sqlite3
sudo apt install php
sudo apt install default-jdk

```

## Funcionamiento

Lo primero es ejecutar todos los comandos anteriores. Luego, debes ver en que versión tienes el Java ( java --version ) para editar el archivo 'java/BuscadorAvesCompiler.sh' en la linea donde especifico que versión uso para compilar, ahi deberas poner la versión que uses tú. Para saber tu versión, solo mira la misma ruta del script y averiguaras la tuya, edita el archivo, guardalo y ya podrás ejecutarlo correctamente.

Antes de ejecutar ese script, deberás ejecutar el 'run-api-server.sh' para que se ponga en funcionamiento el servicio y así no te dará errores.
