sta actividad he aprendido a utilizar Git para controlar las versiones de los archivos y GitHub para colaborar en proyectos de software. He comprendido la importancia de mantener un historial de cambios y cómo sincronizar los repositorios locales con los remotos.
# Modificación realizada desde la copia del repositorio para la actividad A6 de GitHub.
#Modificación realizada desde el repositorio original para completar la actividad A6.

## A6. GitHub
Actividad sobre el uso de GitHub y la colaboración en proyectos de software.
# Explicación de los comandos utilizados en la actividad A6

Durante la actividad he utilizado Git desde el terminal de Visual Studio Code para gestionar el repositorio y sincronizar los cambios con GitHub.

- `git fetch`: consulta si hay cambios nuevos en el repositorio remoto sin aplicarlos todavía a los archivos locales.
- `git status`: muestra el estado de los archivos y si hay cambios pendientes.
- `git log --oneline`: muestra el historial de commits de forma resumida.
- `git pull`: descarga e integra los cambios del repositorio remoto en el repositorio local.
- `git add .`: prepara todos los cambios realizados para incluirlos en el siguiente commit.
- `git commit -m "mensaje"`: guarda los cambios en el historial local con un mensaje que explica qué se ha modificado.
- `git push`: sube los commits locales a GitHub.
- `git clone`: crea una copia local de un repositorio remoto.
- `git show`: permite consultar los detalles de un commit concreto.
- `ssh -T git@github.com`: comprueba que la autenticación con GitHub mediante SSH funciona correctamente.

## Problema encontrado

El principal problema fue que los repositorios local y remoto tenían historiales diferentes y, al principio, Git no permitía subir los cambios. Para solucionarlo, integramos los cambios del repositorio remoto mediante `git pull` y después utilizamos `git push` para sincronizar los cambios.

También trabajé con una copia del repositorio para comprobar cómo los cambios realizados en ella podían descargarse en el repositorio original y cómo los cambios del original podían subirse de nuevo a GitHub.

Finalmente, utilicé el terminal integrado de Visual Studio Code para ejecutar los comandos y comprobar el estado del repositorio.
## IMAGENES
![Imagen 1](cap1.1act6.png)
![Imagen 2](cap1.2act6.png)
![Imagen 3](cap1.3act6.png)