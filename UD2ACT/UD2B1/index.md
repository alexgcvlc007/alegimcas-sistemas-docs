cat << 'EOF' > index.md
# B2-A1. Arquitectura del procesador y compilación de un programa en C

## 1. Identificar la arquitectura del procesador
* **Comando `uname -m` y `lscpu`:** Muestra la arquitectura y detalles del procesador.

> **Captura 1:** Resultado de `uname -m` y `lscpu`.
> ![Arquitectura del procesador](./images/cap1-lscpu.png)

## 2. Preparar el entorno de trabajo
* Comprobación de versiones y entorno de desarrollo.

> **Captura 2:** Verificación de GCC y entorno.
> ![Entorno de trabajo](./images/cap2-vscode.png)

## 3. Crear un programa en C
* Código fuente en `main.c`.

> **Captura 3:** Código fuente en C.
> ![Código fuente en C](./images/cap3-codigo.png)

## 4. Compilar el programa
* Compilación con `gcc -O0 main.c -o suma`.

> **Captura 4:** Proceso de compilación.
> ![Compilación y archivos](./images/cap4-compilacion.png)

## 5. Ejecutar el programa
* Ejecución con `./suma`.

> **Captura 5:** Ejecuciones con varios valores.
> ![Ejecución del programa](./images/cap5-ejecucion.png)

## 6. Identificar el ejecutable generado
* Uso de `file` y `ls -lh`.

> **Captura 6:** Identificación de archivos.
> ![Identificación de archivos](./images/cap6-file.png)

## 7. Examinar el código ensamblador
* Generación y lectura de `assembly.txt`.

> **Captura 7:** Código ensamblador.
> ![Código ensamblador](./images/cap7-assembly.png)

## 8. Examinar el código máquina
* Visualización conjunta en `machine-code-and-assembly.txt`.

> **Captura 8:** Código máquina y ensamblador.
> ![Código máquina](./images/cap8-machine.png)

## 9. Evolución de los lenguajes de programación
* Comparativa de niveles.

> **Captura 9:** Evolución de lenguajes.
> ![Evolución de lenguajes](./images/c0.ap9-evolucion.png)
EOF