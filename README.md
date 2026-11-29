# C1010
Introducción a la programación científica de la Maestría de Bioinformática UNIR México

* Creación y configuración del repositorio

Acceso a GitHub

Para iniciar la actividad, se ingresó a GitHub con una cuenta personal. El propósito fue crear un espacio de trabajo que permitiera organizar los archivos de la asignatura, registrar sus modificaciones y facilitar la colaboración entre los integrantes del equipo.

![Acceso a GitHub](GENERAL/CREACI%C3%93N%20Y%20CONFIGURACI%C3%93N%20DEL%20REPOSITORIO/evidencias/ACCESO%20A%20GitHUB.png)

*Acceso a GitHub desde la cuenta personal.*

* Creación del repositorio

Se seleccionó la opción de crear un nuevo repositorio y se establecieron los siguientes parámetros:

| Parámetro | Configuración | Justificación |
| --- | --- | --- |
| Propietario | Mariana871031 | Cuenta desde la cual se creó el repositorio. |
| Nombre | C1010 | Identifica el repositorio de la actividad académica. |
| Descripción | Introducción a la programación científica de la Maestría de Bioinformática UNIR México | Permite reconocer el propósito del proyecto. |
| Visibilidad | Público | Facilita la consulta del contenido por los integrantes del equipo y otras personas. |
| README | Activado | Proporciona un archivo inicial para documentar el proyecto. |
| `.gitignore` | Sin plantilla | No se definieron exclusiones iniciales; podrán incorporarse cuando sean necesarias. |
| Licencia | GNU General Public License v3.0 | Establece condiciones para utilizar, modificar y distribuir el código. |

![Creación del repositorio](GENERAL/CREACI%C3%93N%20Y%20CONFIGURACI%C3%93N%20DEL%20REPOSITORIO/evidencias/CREACI%C3%93N%20DEL%20REPOSITORIO.png)

*Parámetros seleccionados antes de crear el repositorio.*

Una vez definidos los parámetros, se seleccionó **Crear repositorio**. La activación del README y la selección de una licencia.
**Repositorio:** [C1010](https://github.com/Mariana871031/C1010)

* Configuración de Git en el equipo local

Se utilizó la terminal UCRT64 para configurar la identidad de trabajo en Git. Esta configuración permite asociar las confirmaciones de cambios (commits) con su autor y facilita la identificación de las aportaciones de cada integrante.

```bash
git config --global user.name "Mariana Martinez"
git config --global user.email "TU_CORREO"
```

El parámetro `--global` aplica la configuración a los repositorios utilizados por el usuario en el equipo. `user.name` establece el nombre que se registra en los commits y `user.email` define el correo asociado. Estos valores identifican al autor de los cambios, pero no sustituyen la autenticación con GitHub.

Para consultar la configuración se ejecutó:

```bash
git config --global user.name
git config --global user.email
git config --list
```

Los dos primeros comandos consultan los datos individuales y el último permite visualizar la configuración disponible de Git.

![Configuración de Git](GENERAL/CREACI%C3%93N%20Y%20CONFIGURACI%C3%93N%20DEL%20REPOSITORIO/evidencias/CONFIGURACI%C3%93N%20DE%20GIT.png)

*Fragmento del historial de comandos de configuración y consulta.*

* Organización y continuidad del trabajo

Para integrar la aportación de manera ordenada con las actividades de mis compañeros, se concentra la documentación de esta primera etapa en una carpeta específica, con un archivo README en formato Markdown y una subcarpeta para las evidencias. Esto permitirá identificar fácilmente las instrucciones y sus capturas correspondientes, sin duplicar los apartados de clonación, creación de archivos, registro de cambios y uso de Visual Studio Code que desarrollarán otros integrantes.

La actividad permitió establecer los parámetros iniciales del repositorio y configurar la identidad de Git en el equipo local. Esta primera etapa proporciona la base para continuar con la clonación y el desarrollo colaborativo del proyecto. Las evidencias muestran los parámetros seleccionados y el historial de los comandos ejecutados; este último no incluye las respuestas de la terminal.


Cada integrante del equipo configuró su usuario y correo utilizando los siguientes cmomandos

```
git config --global user.name "Nombre completo"
git config --global user.email "Correo"
```
Esto con el fin de poder identificar al autor de cada `commit`

Para revisar que la configuración de los usuarios es correcta se puede utilizar `git config --global --list`

Tras la configuración se clonó el repositorio realizado en github introduciendo el comando `git clone git@github.com:Mariana871031/c1010.git` para ello se hizo uso del enlace SSH.


La edición del archivo creado se puede realizar con VS CODE, para ello se utiliza el comando `code nombre_archivo`.
Al finalizar la edición guardamos los cambios con: 

```
Cmd+s
Ctrl + Shift + G
Click en commmit
```

Cada editor del repositorio practicó con diferentes recursos en Markdown

Las tablas se escribieron de la siguiente manera
<img width="553" height="205" alt="Screenshot 2026-11-27 223909_edited" src="https://github.com/user-attachments/assets/966ab106-6410-492c-b409-8eda3c677a4f" />

Las negritas y listado se integraron de esta forma
<img width="457" height="267" alt="Captura de pantalla 2026-11-28 a la(s) 1 34 05 p m" src="https://github.com/user-attachments/assets/e692d05e-f569-463e-94f3-2b25c8260dfe" />

