# A4. Markdown

**Módulo:** Entornos de Desarrollo  
**Curso:** 1.º DAW

## Introducción

Markdown es un lenguaje de marcado ligero que permite crear documentos utilizando una sintaxis sencilla.

En esta actividad se muestran diferentes elementos de Markdown, el código utilizado y el resultado que producen en la previsualización de Visual Studio Code.

# 1. Encabezados

Los encabezados permiten organizar el contenido de un documento en diferentes niveles. Se utiliza el símbolo `#`; cuantos más símbolos se escriben, menor es el nivel del encabezado.

### Código Markdown

```markdown
# Encabezado 1
## Encabezado 2
### Encabezado 3
#### Encabezado 4
##### Encabezado 5
###### Encabezado 6
```

### Resultado

# Encabezado 1
## Encabezado 2
### Encabezado 3
#### Encabezado 4
##### Encabezado 5
###### Encabezado 6

### Captura

![Encabezados](images/cap1act4png.png)

Los encabezados deben seguir una estructura jerárquica. El nivel 1 es el título principal y los niveles inferiores son apartados y subapartados. No se deben elegir solo por su tamaño visual, porque también organizan el contenido.

# 2. Párrafos

Los párrafos separan diferentes ideas. Para crear uno nuevo, se deja una línea en blanco.

### Código Markdown

```markdown
Este es el primer párrafo de ejemplo.

Este es el segundo párrafo de ejemplo.
```

### Resultado

Este es el primer párrafo de ejemplo.

Este es el segundo párrafo de ejemplo.

### Captura

![Párrafos](images/cap2act4.png)

# 3. Formato de texto

Markdown permite cambiar la apariencia del texto mediante símbolos.

### Código Markdown

```markdown
**Este texto está en negrita.**

*Este texto está en cursiva.*

***Este texto está en negrita y cursiva.***

~~Este texto está tachado.~~
```

### Resultado

**Este texto está en negrita.**

*Este texto está en cursiva.*

***Este texto está en negrita y cursiva.***

~~Este texto está tachado.~~

### Captura

![Formato de texto](images/cap3act4.png)

# 4. Listas

Las listas sirven para organizar elementos relacionados.

## Lista no ordenada

### Código Markdown

```markdown
- Java
- HTML
- CSS
- SQL
```

### Resultado

- Java
- HTML
- CSS
- SQL

## Lista ordenada

### Código Markdown

```markdown
1. Abrir Visual Studio Code
2. Crear un archivo
3. Escribir el código
4. Guardar el documento
```

### Resultado

1. Abrir Visual Studio Code
2. Crear un archivo
3. Escribir el código
4. Guardar el documento

## Lista anidada

### Código Markdown

```markdown
- Lenguajes
  - Java
  - JavaScript
- Herramientas
  - Git
  - Visual Studio Code
```

### Resultado

- Lenguajes
  - Java
  - JavaScript
- Herramientas
  - Git
  - Visual Studio Code

## Lista de tareas

### Código Markdown

```markdown
- [x] Crear el archivo index.md
- [x] Escribir los ejemplos
- [ ] Realizar las capturas
- [ ] Entregar la actividad
```

### Resultado

- [x] Crear el archivo index.md
- [x] Escribir los ejemplos
- [ ] Realizar las capturas
- [ ] Entregar la actividad

### Captura

![Listas](images/cap5act4.png)

# 5. Enlaces

Los enlaces permiten acceder a páginas web. Se escribe el texto entre corchetes y la dirección entre paréntesis.

### Código Markdown

```markdown
[Documentación oficial de GitHub Flavored Markdown](https://github.github.com/gfm/)
```

### Resultado

[Documentación oficial de GitHub Flavored Markdown](https://github.github.com/gfm/)

### Captura

![Enlaces](images/cap6act4.png)

# 6. Imágenes

Se puede insertar una imagen del proyecto mediante una ruta relativa.

### Código Markdown

```markdown
![Captura de ejemplo](images/cap1act4png.png)
```

### Resultado

![Captura de ejemplo](images/cap1act4png.png)

El texto alternativo describe la imagen. Ayuda a las personas que utilizan lectores de pantalla y se muestra si la imagen no puede cargarse.

### Captura

![Imágenes](images/cap7act4.png)

# 7. Citas

Las citas destacan una frase o texto. Se utiliza `>` al comienzo de la línea.

## Cita sencilla

### Código Markdown

```markdown
> Markdown permite escribir documentos de forma sencilla.
```

### Resultado

> Markdown permite escribir documentos de forma sencilla.

## Cita de varias líneas

### Código Markdown

```markdown
> Markdown es un lenguaje de marcado ligero.
>
> Permite organizar y dar formato al contenido.
```

### Resultado

> Markdown es un lenguaje de marcado ligero.
>
> Permite organizar y dar formato al contenido.

### Captura

![Citas](images/cap8act4.png)

# 8. Código en línea

El código en línea muestra comandos, nombres de archivos o rutas dentro de una frase. Se utilizan comillas invertidas.

### Código Markdown

```markdown
El comando `pwd` muestra la ruta actual.

El archivo `index.md` contiene el documento.

La ruta `images/` almacena las capturas.
```

### Resultado

El comando `pwd` muestra la ruta actual.

El archivo `index.md` contiene el documento.

La ruta `images/` almacena las capturas.

### Captura

![Código en línea](images/cap9act4.png)

# 9. Bloques de código

Los bloques permiten mostrar varias líneas. Se abren y cierran con tres comillas invertidas. Indicar un lenguaje después de las comillas permite aplicar resaltado de sintaxis.

## Bloque Bash

### Código Markdown

```markdown
```bash
mkdir images
cd images
pwd
```
```

### Resultado

```bash
mkdir images
cd images
pwd
```

## Bloque JavaScript

### Código Markdown

```markdown
```javascript
let nombre = "Alex";
console.log(nombre);
```
```

### Resultado

```javascript
let nombre = "Alex";
console.log(nombre);
```

## Bloque de texto sin formato

### Código Markdown

```markdown
```
Este es un bloque de texto sin formato.
Markdown no interpreta los símbolos.
```
```

### Resultado

```
Este es un bloque de texto sin formato.
Markdown no interpreta los símbolos.
```

### Capturas

![Bloque Bash](images/cap10act4.png)

![Bloques JavaScript y texto](images/cap11act4.png)

# 10. Tablas

Las tablas permiten organizar información en filas y columnas. Se utilizan barras verticales `|` para separar las columnas y guiones `-` para crear la fila de encabezados.

### Código Markdown

```markdown
| Herramienta | Utilidad | Módulo |
|---|---|---|
| Java | Programación | PRO |
| Git | Control de versiones | ED |
| SQL | Bases de datos | BD |
```

### Resultado

| Herramienta | Utilidad | Módulo |
|---|---|---|
| Java | Programación | PRO |
| Git | Control de versiones | ED |
| SQL | Bases de datos | BD |

### Captura

![Tablas](images/cap12act4.png)

# 11. Línea horizontal

Una línea horizontal permite separar diferentes secciones de un documento.

Se puede crear utilizando tres guiones, tres asteriscos o tres guiones bajos.

### Código Markdown

```markdown
---
```

### Resultado

---

### Captura

![Línea horizontal](images/cap13act4.png)

# 12. Caracteres especiales

Algunos caracteres tienen un significado especial en Markdown. Para mostrarlos literalmente se puede utilizar la barra invertida `\` delante del carácter.

## Ejemplo 1. Asterisco

### Problema

El asterisco se utiliza para crear texto en cursiva.

### Código Markdown

```markdown
\*Este texto no está en cursiva\*
```

### Resultado

\*Este texto no está en cursiva\*

## Ejemplo 2. Guion bajo

El guion bajo también puede utilizarse para crear texto en cursiva.

### Código Markdown

```markdown
\_texto\_
```

### Resultado

\_texto\_

## Ejemplo 3. Corchetes

Los corchetes se utilizan para definir el texto de un enlace.

### Código Markdown

```markdown
\[Texto entre corchetes\]
```

### Resultado

\[Texto entre corchetes\]

### Capturas

![Caracteres especiales](images/cap14act4.png)

![Más ejemplos de caracteres especiales](images/cap15act4.png)

# 13. Referencias

Para realizar esta actividad se han consultado las siguientes fuentes:

- [CommonMark](https://commonmark.org/)
- [GitHub Flavored Markdown](https://github.github.com/gfm/)
- [Visual Studio Code](https://code.visualstudio.com/docs)

### Captura

![Referencias y conclusión](images/cap16act4.png)

## Conclusión

Markdown es una herramienta sencilla que permite crear documentos organizados y fáciles de leer.

Durante esta actividad se han aprendido diferentes elementos de Markdown, como encabezados, listas, enlaces, imágenes, tablas y bloques de código.

La previsualización de Visual Studio Code permite comprobar el resultado de los elementos mientras se escribe el documento.