# A2. Análisis de procesadores Intel y AMD

---

# PARTE OBLIGATORIA — INTEL (PDF 1: Apartados 1 y 2)

## 1. Catálogo de procesadores Intel

### 1.1. Familias, gamas y modelos

> **CAPTURA 1.1 — Catálogo Intel Core Ultra (Series 2):**  
> En la web oficial de Intel ARK (*Intel Core Ultra Processors Series 2*), activa el filtro **Desktop** y captura la tabla mostrando juntos los modelos **Core Ultra 5 245K**, **Core Ultra 7 265K** y **Core Ultra 9 285K** con sus núcleos y caché.

![Captura 1.1](cap1.3.png)

**Respuestas:**
1. **¿Cuál de los tres modelos tiene más núcleos?**  
   El **Intel Core Ultra 9 285K**, con un total de **24 núcleos** (8 P-cores + 16 E-cores).
2. **¿Cuál dispone de mayor memoria caché?**  
   El **Intel Core Ultra 9 285K**, con **36 MB** de Intel Smart Cache (frente a los 30 MB del 265K y los 24 MB del 245K).
3. **¿Por qué no basta con conocer la denominación comercial para saber cuántos núcleos tiene un procesador?**  
   Porque los números comerciales (5, 7, 9) solo indican la gama o posicionamiento relativo dentro de una generación, pero la cantidad exacta de núcleos y su reparto varían según el modelo concreto, su arquitectura y su segmento.

---

### 1.2. Sufijos comerciales y gráficos integrados

> **CAPTURA 1.2 — Variantes del Core Ultra 7 265:**  
> Busca en el catálogo las variantes **265, 265F, 265K y 265KF**. Captura la vista comparativa o las filas donde se vean sus nombres y la columna/campo **GPU Name**.

![Captura 1.2a](cap1.2.png)  
![Captura 1.2b](cap1.3.png)

**Respuestas:**
1. **¿Qué variantes carecen de GPU integrada activa?**  
   Las variantes con el sufijo F: **Core Ultra 7 265F** y **Core Ultra 7 265KF**.
2. **¿Qué variantes tienen el multiplicador desbloqueado?**  
   Las variantes con el sufijo K: **Core Ultra 7 265K** y **Core Ultra 7 265KF**.
3. **¿Qué inconveniente práctico tendría elegir un modelo F si no disponemos de tarjeta gráfica dedicada?**  
   El equipo no podría mostrar señal de vídeo en el monitor, por lo que sería imposible utilizarlo de forma gráfica hasta instalar una tarjeta gráfica dedicada.

---

### 1.3. Fechas de lanzamiento y evolución de las gamas

> **CAPTURA 1.3 — Comparativa Core Ultra 5 250K Plus vs Core Ultra 7 270K Plus:**  
> Muestra los campos **Launch Date**, **Total Cores** y **Cache** para ambos modelos.

![Captura 1.3](cap1.1.png)

**Respuesta:**
* **¿Cuál tiene más núcleos y cuál dispone de mayor caché?**  
  El **Core Ultra 7 270K Plus** dispone tanto de mayor número de núcleos (**24 núcleos**, frente a los **18 núcleos** del 250K Plus) como de mayor capacidad de memoria caché (**36 MB** de Smart Cache frente a los **30 MB** del 250K Plus), compartiendo ambos una fecha de lanzamiento de **Q1'26**.

---

## 2. Ficha técnica del Intel Core Ultra 7 265

### 2.1. Identificación, segmento y fecha

> **CAPTURA 2.1 — Essentials y Supplemental Information (Core Ultra 7 265):**  
> Dentro de la ficha oficial del *Intel Core Ultra 7 265*, captura los apartados **Essentials** y **Supplemental Information**.

![Captura 2.1](cap2.1.png)

**Respuesta:**
* Su nombre en clave (*Code Name*) es **Arrow Lake**, está diseñado para el segmento de sobremesa (**Desktop**) y su fecha de lanzamiento fue en el primer trimestre de 2025 (**Q1'25**).

---

### 2.2. Núcleos de rendimiento, núcleos de eficiencia e hilos

> **CAPTURA 2.2 — CPU Specifications y Advanced Technologies:**  
> Captura en *CPU Specifications* los campos de núcleos e hilos, junto con el campo **Intel Hyper-Threading Technology**.

![Captura 2.2a](cap2.4.png)  
![Captura 2.2b](cap2.3.png)

**Respuestas:**
1. **¿Cuántos P-cores y E-cores tiene? ¿Cuántos núcleos suma?**  
   Tiene **8 P-cores** y **12 E-cores**, lo que suma un total de **20 núcleos** físicos.
2. **¿Cuántos hilos hardware anuncia?**  
   Anuncia **20 hilos** (*Total Threads*).
3. **¿Dispone de Hyper-Threading?**  
   **No**, en esta arquitectura (Arrow Lake) Intel ha prescindido de la tecnología Hyper-Threading.

---

### 2.3. Frecuencia base, turbo y rendimiento

> **CAPTURA 2.3 — Frecuencias de reloj:**  
> Dentro de *CPU Specifications*, captura los campos de frecuencia.

![Captura 2.3](cap2.4.png)

**Respuesta:**
* Los núcleos que alcanzan mayor frecuencia turbo son los **P-cores**, llegando hasta los **5.3 GHz**. No es una velocidad constante, sino un pico máximo puntual bajo ciertas condiciones de carga.

---

### 2.4. Memoria caché L2 y L3

> **CAPTURA 2.4 — Caché L2 y Smart Cache:**  
> Dentro de *CPU Specifications*, captura los campos **Cache** y **Total L2 Cache**.

![Captura 2.4](cap2.4.png)

**Respuesta:**
* Intel indica una capacidad de **30 MB** para *Intel Smart Cache* y **36 MB** para la *Total L2 Cache*.

---

### 2.5. Potencia, refrigeración y temperatura

> **CAPTURA 2.5 — Potencia y temperatura máxima:**  
> Captura la potencia y la temperatura máxima de funcionamiento.

![Captura 2.5](cap2.4.png)

**Respuesta:**
* La potencia base es de **65 W**, la turbo máxima de **182 W** y la temperatura máxima (*Max Operating Temperature*) es de **105 °C**.

---

### 2.6. Memoria RAM, canales y ECC

> **CAPTURA 2.6 — Memory Specifications:**  
> Captura los campos de memoria RAM, canales y soporte ECC.

![Captura 2.6](cap2.6.png)

**Respuesta:**
* Admite memoria **DDR5**, soporta hasta **256 GB** y dispone de **2 canales de memoria** (*Dual Channel*).

---

### 2.7. Gráficos integrados y NPU

> **CAPTURA 2.7 — GPU Specifications y NPU Specifications:**  
> Captura las secciones de gráficos y NPU.

![Captura 2.7](cap2.7.png)

**Respuesta:**
* Incorpora gráficos integrados **Intel® Graphics** y NPU para IA (*Intel® AI Boost*).

---

### 2.8. PCI Express, socket y virtualización

> **CAPTURA 2.8 — Expansion Options, Package y Security & Reliability:**  
> Captura carriles PCIe, socket y tecnologías de virtualización.

![Captura 2.8](cap2.8.png)

**Respuesta:**
* Admite **PCIe 5.0 y 4.0**, utiliza socket LGA y **sí es compatible** con tecnologías de virtualización (VT-x / VT-d).

---
---

# PARTE OPCIONAL — AMD (PDF 2: Apartados 3 y 4)

## 3. Catálogo de procesadores AMD

### 3.1. Series Ryzen y denominaciones comerciales

> **CAPTURA 3.1 — Tabla de especificaciones AMD Ryzen Serie 9000:**  
> Captura la tabla mostrando modelos Ryzen 5, 7 y 9.

![Captura 3.1](cap3.1.png)

**Respuesta:**
* La gama **Ryzen 9** presenta mayor número de núcleos físicos.

---

### 3.2. Modelos G y X3D

> **CAPTURA 3.2 — Serie G y Rendimiento Gráfico Integrado:**  
> Captura la comparativa de los procesadores **Serie G** con gráficos Radeon.

![Captura 3.2](cap.3.2.png)

**Respuestas:**
1. **¿Para qué tipo de equipo puede resultar especialmente interesante un Ryzen G?**  
   Para equipos compactos u ofimáticos sin tarjeta gráfica dedicada.
2. **¿Qué memoria aumenta la tecnología 3D V-Cache?**  
   Aumenta la capacidad de la **memoria caché L3**.

---

### 3.3. Arquitectura Zen y tecnologías de memoria

> **CAPTURA 3.3 — Arquitectura Zen 5 y AMD EXPO:**  
> Captura las menciones a la arquitectura **Zen 5** y **AMD EXPO**.

![Captura 3.3](cap3.3.png)

**Respuesta:**
* **¿Qué componente del ordenador se configura mediante AMD EXPO?**  
  La **memoria RAM (DDR5)** para aplicar perfiles de overclocking.

---

## 4. Ficha técnica del AMD Ryzen 7 9700X

### 4.1. Arquitectura, núcleos y SMT

> **CAPTURA 4.1 — Especificaciones generales:**  
> Captura familia, arquitectura, núcleos e hilos.

![Captura 4.1](cap4.1.png)

**Respuesta:**
* Utiliza arquitectura **Zen 5**, cuenta con **8 núcleos** y **16 hilos** por SMT.

---

### 4.2. Frecuencias y tres niveles de caché

> **CAPTURA 4.2 — Frecuencias y Cachés:**  
> Captura reloj base, turbo y niveles L1, L2 y L3.

![Captura 4.2](cap4.2.png)

**Respuesta:**
* Frecuencia turbo máxima de hasta **5.5 GHz**, **8 MB de caché L2** y **32 MB de caché L3**.

---

### 4.3. TDP, temperatura y refrigeración

> **CAPTURA 4.3 — TDP y Tjmax:**  
> Captura TDP y temperatura máxima.

![Captura 4.3](cap4.3.png)

**Respuesta:**
* TDP de **65 W** y temperatura máxima (*Tjmax*) de **95 °C**.

---

### 4.4. Socket, placa base y overclocking

> **CAPTURA 4.4 — Plataforma y Overclocking:**  
> Captura socket y virtualización.

![Captura 4.4](cap4.4.png)

**Respuesta:**
* Utiliza socket **AM5**, admite overclocking y es compatible con **AMD-V**.

---

### 4.5. PCI Express y memoria RAM

> **CAPTURA 4.5 — Conectividad:**  
> Captura PCIe y memoria RAM.

![Captura 4.5](cap4.5.png)

**Respuesta:**
* Soporta **PCIe 5.0** y memoria RAM DDR5 en doble canal.

---

### 4.6. Gráficos integrados

> **CAPTURA 4.6 — Gráficos integrados:**  
> Captura la tarjeta gráfica integrada.

![Captura 4.6](cap4.6.png)

**Respuesta:**
* Incorpora gráficos **AMD Radeon™ Graphics**.