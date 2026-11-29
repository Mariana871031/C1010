# 1. Creación y configuración del repositorio

**Asignatura:** Introducción a la Programación Científica  
**Programa:** Maestría en Bioinformática – UNIR México  
**Responsable:** Mariana Martínez Meza

## 1.1 Acceso a GitHub

Para iniciar la actividad, se ingresó a GitHub con una cuenta personal. El propósito fue crear un espacio de trabajo que permitiera organizar los archivos de la asignatura, registrar sus modificaciones y facilitar la colaboración entre los integrantes del equipo.

![Acceso a la plataforma GitHub](evidencias/ACCESO%20A%20GitHUB.png)

*Figura 1. Acceso a GitHub desde la cuenta personal.*

## 1.2 Creación del repositorio

Se seleccionó la opción de crear un nuevo repositorio y establecí los siguientes parámetros:

| Parámetro | Configuración | Justificación |
| --- | --- | --- |
| Propietario | Mariana871031 | Cuenta desde la cual se creó el repositorio. |
| Nombre | C1010 | Identifica el repositorio de la actividad académica. |
| Descripción | Introducción a la programación científica de la Maestría de Bioinformática UNIR México | Permite reconocer el propósito del proyecto. |
| Visibilidad | Público | Facilita la consulta del contenido por los integrantes del equipo y otras personas. |
| README | Activado | Proporciona un archivo inicial para documentar el proyecto. |
| `.gitignore` | Sin plantilla | No se definieron exclusiones iniciales; podrán incorporarse cuando sean necesarias. |
| Licencia | GNU General Public License v3.0 | Establece condiciones para utilizar, modificar y distribuir el código. |

![Parámetros de creación del repositorio](evidencias/CREACI%C3%93N%20DEL%20REPOSITORIO.png)

*Figura 2. Parámetros seleccionados antes de crear el repositorio.*

Una vez definidos los parámetros, se seleccionó **Crear repositorio**. La activación del README y la selección de una licencia.
**Repositorio:** [C1010](https://github.com/Mariana871031/C1010)

## 1.3 Configuración de Git en el equipo local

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

![Historial de los comandos de configuración](evidencias/CONFIGURACI%C3%93N%20DE%20GIT.png)

*Figura 3. Fragmento del historial de comandos de configuración y consulta. Se ocultó el correo electrónico por privacidad.*

## 1.4 Organización y continuidad del trabajo

Para integrar la aportación de manera ordenada con las actividades de mis compañeros, se concentra la documentación de esta primera etapa en una carpeta específica, con un archivo README en formato Markdown y una subcarpeta para las evidencias. Esto permitirá identificar fácilmente las instrucciones y sus capturas correspondientes, sin duplicar los apartados de clonación, creación de archivos, registro de cambios y uso de Visual Studio Code que desarrollarán otros integrantes.

## 1.5 Resultado de la primera etapa

La actividad permitió establecer los parámetros iniciales del repositorio y configurar la identidad de Git en el equipo local. Esta primera etapa proporciona la base para continuar con la clonación y el desarrollo colaborativo del proyecto. Las evidencias muestran los parámetros seleccionados y el historial de los comandos ejecutados; este último no incluye las respuestas de la terminal.
