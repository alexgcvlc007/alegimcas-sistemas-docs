# A5. Análisis de almacenamiento, GPU y periféricos

**Autor/a:** [Tu Nombre y Apellidos]  
**Fecha:** [Fecha de realización]  
**Sistema Operativo:** [Ej. Ubuntu 24.04 LTS / Linux Mint / Debian]  

---

## 1. Dispositivos de almacenamiento

Tras abrir el terminal y ejecutar el comando `lsblk -o NAME,TYPE,SIZE,MODEL,TRAN`, se ha obtenido la siguiente salida:

![Captura de pantalla 1. Dispositivos de almacenamiento](captura1.png)
*Figura 1: Resultado del comando `lsblk -o NAME,TYPE,SIZE,MODEL,TRAN` con la identidad digital visible.*

### Tabla de dispositivos detectados

| Dispositivo | Capacidad | Modelo | Tipo de conexión |
| :--- | :--- | :--- | :--- |
| `[Ej. nvme0n1 o sda]` | `[Ej. 476,9G o 500G]` | `[Ej. Samsung SSD 980]` | `[Ej. nvme / sata / usb]` |
| `[Si hay más discos, añádelos]` | `[Capacidad]` | `[Modelo]` | `[Conexión]` |

### ¿Se puede determinar con este comando si el almacenamiento es HDD o SSD?

**Respuesta:** No de forma directa y garantizada en todos los casos, aunque se puede intuir.  
**Justificación:** El comando `lsblk` con los parámetros indicados muestra el tipo de interfaz o bus de transporte (`TRAN`), como `nvme` (que siempre corresponde a unidades SSD) o `sata` (que pueden ser tanto HDD mecánicos como SSD de 2,5"). Aunque en ocasiones el nombre del modelo (`MODEL`) incluye las siglas "SSD", el comando por sí solo no consulta la velocidad de rotación ni el tipo de memoria interna. Para confirmarlo en Linux sin permisos de administrador, habría que revisar el archivo `/sys/block/<dispositivo>/queue/rotational` (donde `0` indica SSD y `1` indica HDD).

---

## 2. Tarjeta gráfica (GPU)

Al ejecutar el comando `lspci | grep -Ei 'vga|3d|display'` en el terminal, el sistema muestra el adaptador gráfico conectado al bus PCI:

![Captura de pantalla 2. Identificación de la GPU](captura2.png)
*Figura 2: Identificación del controlador gráfico mediante `lspci`.*

### Características de la GPU

| Característica | Resultado |
| :--- | :--- |
| **Fabricante** | `[Ej. Intel Corporation / NVIDIA / AMD]` |
| **Modelo** | `[Ej. UHD Graphics 620 / GeForce RTX 3060]` |
| **Integrada o dedicada** | `[Ej. Integrada (iGPU) / Dedicada (dGPU)]` |
| **Fuente consultada** | `[Enlace oficial a Intel ARK, TechPowerUp, AMD o NVIDIA]` |

---

## 3. Identificación de periféricos

### Tabla de periféricos del puesto de trabajo

| Periférico | Entrada / Salida / Entrada y salida | Interfaz de conexión |
| :--- | :--- | :--- |
| **Teclado** | Entrada | `[Ej. USB / PS/2 / Integrado (portátil) / Bluetooth]` |
| **Ratón** | Entrada | `[Ej. USB / Inalámbrico (receptor USB) / Touchpad interno]` |
| **Monitor** | Salida | `[Ej. HDMI / DisplayPort / VGA / Interno eDP (portátil)]` |

A continuación, se ejecuta el comando `lsusb` para listar los dispositivos conectados a los buses USB del sistema:

![Captura de pantalla 3. Dispositivos USB](captura3.png)
*Figura 3: Salida del comando `lsusb` mostrando los buses y dispositivos USB.*

### Análisis de los resultados de `lsusb`

* **Periféricos reconocidos:** `[Escribe aquí los dispositivos que identifiques por su nombre en la salida, por ejemplo: "Logitech, Inc. Optical Mouse", "Chicony Electronics Co., Ltd Integrated Camera", etc. Si alguno solo muestra su ID hexadecimal, indícalo]`.
* **¿Por qué no aparecen todos los periféricos en `lsusb`?** Porque `lsusb` únicamente lista los dispositivos conectados a través del bus USB. Otros periféricos del ordenador utilizan buses o interfaces diferentes, como **HDMI, DisplayPort o VGA** para los monitores, **PCIe / I2C / PS/2** para teclados y touchpads integrados en ordenadores portátiles, o conectores **Jack de 3,5 mm** para audio.

---

## 4. Reconocimiento de dispositivos de entrada

Tras ejecutar `cat /proc/bus/input/devices`, el kernel de Linux muestra todos los dispositivos de entrada registrados por el subsistema de eventos:

![Captura de pantalla 4. Dispositivos de entrada](captura4.png)
*Figura 4: Salida de `/proc/bus/input/devices` señalando el teclado y el ratón.*

### Identificación y análisis

1. **Nombres con los que el sistema reconoce cada dispositivo:**
   * **Teclado:** `[Copia aquí el texto exacto de la línea N: Name="..." del teclado]`
   * **Ratón:** `[Copia aquí el texto exacto de la línea N: Name="..." del ratón o touchpad]`

2. **¿Qué demuestra esta información sobre el reconocimiento automático de periféricos?**  
   Demuestra que el kernel de Linux incorpora sistemas de detección automática (*Plug and Play* y gestión mediante `udev`) capaces de interrogar al hardware en cuanto se conecta o arranca el sistema, leer sus identificadores (`Vendor` y `Product`), cargar los controladores (*drivers*) genéricos o específicos adecuados y asociarlos automáticamente a interfaces de eventos (`/dev/input/eventX`) sin requerir intervención manual ni permisos de administrador.

---

## 5. Configuración de periféricos

Desde la herramienta de **Configuración** del entorno gráfico de Linux, se han revisado los ajustes disponibles para cada periférico:

| Dispositivo | Dos parámetros configurables y sus valores actuales |
| :--- | :--- |
| **Teclado** | 1. `[Ej. Distribución / Idioma: Español (España)]`<br>2. `[Ej. Retardo de repetición: 500 ms / Velocidad: Activada]` |
| **Ratón** | 1. `[Ej. Botón principal: Izquierdo]`<br>2. `[Ej. Velocidad del puntero: Media (50%)]` |
| **Monitor** | 1. `[Ej. Resolución: 1920 × 1080 (16:9)]`<br>2. `[Ej. Frecuencia de actualización: 60,00 Hz]` |

### Efecto de modificar uno de los parámetros de cada dispositivo

* **Teclado:** Si se cambia la distribución del teclado (por ejemplo, de *Español* a *Inglés (EE. UU.)*), cambiaría la asignación lógica de las teclas físicas, haciendo que caracteres como la `ñ` o los acentos dejen de escribirse en su posición habitual y cambien los símbolos de puntuación.
* **Ratón:** Si se cambia el botón principal de *Izquierdo* a *Derecho*, se invertirían las funciones de ambos botones (el clic de selección pasaría al botón derecho y el menú contextual al izquierdo), facilitando su uso para personas zurdas.
* **Monitor:** Si se reduce la resolución de pantalla (por ejemplo, de `1920x1080` a `1280x720`), los elementos de la interfaz se verían más grandes, disminuiría el espacio útil de trabajo en el escritorio y la imagen perdería nitidez al reescalarse en un panel nativo Full HD.

### Capturas de configuración en el entorno gráfico

![Captura de pantalla 5. Configuración del teclado](captura5.png)
*Figura 5: Parámetros de configuración del teclado.*

![Captura de pantalla 6. Configuración del ratón](captura6.png)
*Figura 6: Parámetros de configuración del ratón.*

![Captura de pantalla 7. Configuración del monitor](captura7.png)
*Figura 7: Parámetros de configuración de pantalla / monitor.*

---

## 6. Conclusiones

1. **¿Qué dispositivos has podido identificar directamente desde Linux?**  
   Se han identificado directamente las unidades de almacenamiento internas y su capacidad (`lsblk`), el modelo exacto y fabricante del controlador gráfico (`lspci`), los periféricos conectados por USB (`lsusb`), los dispositivos de entrada reconocidos por el kernel (`cat /proc/bus/input/devices`) y los parámetros operativos del monitor, teclado y ratón desde la interfaz gráfica.

2. **¿Qué información has necesitado consultar en fuentes externas?**  
   Ha sido necesario consultar las especificaciones técnicas oficiales del fabricante de la GPU para confirmar con certeza si el modelo detectado corresponde a una tarjeta gráfica integrada en el procesador (iGPU) o a una tarjeta dedicada independiente (dGPU), así como algún identificador hexadecimal de USB si no mostraba nombre comercial.

3. **¿Qué ventajas ofrece Plug and Play para la utilización de periféricos?**  
   Permite conectar y utilizar periféricos de forma inmediata sin necesidad de reiniciar el equipo