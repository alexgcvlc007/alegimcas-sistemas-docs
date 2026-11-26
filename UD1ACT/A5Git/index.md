# A5. Git

En esta actividad he utilizado Git para crear un repositorio y mantener un historial de los cambios realizados en la documentación.

## 1. Comprobar Git

Primero comprobé que Git estaba instalado en el sistema mediante el siguiente comando:

```bash
git --version
```

El comando mostró la versión de Git instalada.

También comprobé la configuración de Git:

```bash
git config --global --list
```

Comprobé especialmente los datos utilizados para identificar los commits:

```bash
git config --global user.name
git config --global user.email
```

Estos datos permiten identificar al usuario que realiza los commits.

![Comprobación de Git](cap1act5v2.png)

---

## 2. Crear el repositorio

Primero me situé en el directorio correspondiente a la documentación:

```bash
cd ~/usuario-sistemas/docs
```

Comprobé que estaba en el directorio correcto:

```bash
pwd
```

Después inicialicé el repositorio Git:

```bash
git init
```

Al ejecutar este comando se creó el directorio especial `.git`, que contiene la información que Git utiliza para gestionar el repositorio y su historial.

Comprobé también el contenido del directorio:

```bash
ls -la
```

Y comprobé el estado del repositorio:

```bash
git status
```

Finalmente comprobé la rama utilizada:

```bash
git branch --show-current
```

![Creación del repositorio](cap2act5.png)

---

## 3. Primer commit

Primero comprobé el estado del repositorio para identificar los archivos que todavía no estaban siendo seguidos por Git:

```bash
git status
```

Después añadí todos los archivos de la documentación al área de preparación:

```bash
git add .
```

Volví a comprobar el estado:

```bash
git status
```

A continuación realicé el primer commit utilizando el mensaje indicado en la actividad:

```bash
git commit -m "Add initial documentation"
```

Después comprobé que no quedaban cambios pendientes:

```bash
git status
```

Finalmente consulté el historial de commits:

```bash
git log --oneline
```

En el historial aparece el commit `Add initial documentation`.

![Primer commit](cap3act5.png)

---

## 4. Registrar cambios

Después del primer commit realicé una pequeña modificación en el archivo `index.md`.

Añadí información relacionada con la actividad A5 y guardé los cambios.

Después comprobé el estado del repositorio:

```bash
git status
```

Git detectó que el archivo `index.md` había sido modificado.

![Archivo modificado](cap4act5.png)

### Consultar las diferencias

Utilicé el siguiente comando para comprobar exactamente qué había cambiado:

```bash
git diff
```

Este comando permite comparar el estado actual de los archivos con la última versión guardada en un commit.

![Diferencias realizadas](cap5act5.png)

### Preparar el cambio

Después preparé el archivo modificado:

```bash
git add index.md
```

Volví a comprobar el estado:

```bash
git status
```

### Crear el segundo commit

Realicé un segundo commit utilizando un mensaje descriptivo:

```bash
git commit -m "Update main documentation"
```

Este commit guarda la modificación realizada en `index.md`.

### Consultar el historial

Finalmente consulté de nuevo el historial:

```bash
git log --oneline
```

Ahora aparecen los dos commits realizados durante la actividad:

* `Update main documentation`
* `Add initial documentation`

![Historial de commits](cap6act5.png)

---

## 5. Comprobación final

Para comprobar que el repositorio estaba correctamente actualizado ejecuté:

```bash
git status
```

El resultado indicó:

```text
nothing to commit, working tree clean
```

Esto significa que no quedan cambios pendientes de guardar en un commit.

También comprobé el historial:

```bash
git log --oneline
```

El historial contiene los dos commits realizados.

![Comprobación final](cap7act5.png)

---

## 6. Errores encontrados

Durante la realización de la actividad no se encontraron errores importantes.

En caso de encontrar algún error durante el proceso, se solucionó antes de continuar con la actividad.

---

## 7. Conclusión

Con esta actividad he aprendido a utilizar Git para controlar las versiones de una documentación.

He aprendido a inicializar un repositorio, comprobar su estado, añadir archivos, crear commits, consultar las diferencias entre versiones y consultar el historial de cambios mediante `git log`.
