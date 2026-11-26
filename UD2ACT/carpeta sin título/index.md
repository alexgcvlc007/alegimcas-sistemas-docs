# A3. Análisis y comparación de memorias RAM

## 1. Selección de memorias RAM

### Módulo DDR4: Corsair Vengeance LPX 16GB
* **Fabricante y modelo exacto:** Corsair — `CMK16GX4M1E3200C16`[cite: 1]
* **Enlace a la ficha técnica oficial:** [Ficha oficial Corsair DDR4](https://www.corsair.com/es/es/p/memory/cmk16gx4m1e3200c16/vengeancea-lpx-16gb-1-x-16gb-ddr4-dram-3200mhz-c16-memory-kit-black-cmk16gx4m1e3200c16)[cite: 1]
* **Capacidad:** 16 GB (1 x 16 GB)[cite: 1]
* **Velocidad de transferencia:** 3200 MT/s[cite: 1]
* **Latencia CAS (CL):** CL16 (16-20-20-38)
* **Formato:** DIMM (288 pines)
* **Tensión de funcionamiento:** 1,35 V (perfil XMP) / 1,20 V (SPD estándar)
* **Compatibilidad de perfiles:** Intel XMP 2.0
* **Precio de venta:** 194,99 €[cite: 5]
* **Enlace a la tienda consultada:** [Tienda oficial Corsair](https://www.corsair.com/es/es/p/memory/cmk16gx4m1e3200c16/vengeancea-lpx-16gb-1-x-16gb-ddr4-dram-3200mhz-c16-memory-kit-black-cmk16gx4m1e3200c16)[cite: 5]

![Módulo RAM Corsair Vengeance LPX DDR4](ddr4_oficial.png)[cite: 6]

---

### Módulo DDR5: Corsair Vengeance 16GB
* **Fabricante y modelo exacto:** Corsair — `CMK16GX5M1B5200C40`[cite: 3]
* **Enlace a la ficha técnica oficial:** [Ficha oficial Corsair DDR5](https://www.corsair.com/es/es/p/memory/cmk16gx5m1b5200c40/vengeance-16gb-1x16gb-ddr5-dram-5200mts-c40-memory-kit-black-cmk16gx5m1b5200c40)[cite: 3]
* **Capacidad:** 16 GB (1 x 16 GB)[cite: 3, 4]
* **Velocidad de transferencia:** 5200 MT/s[cite: 4]
* **Latencia CAS (CL):** CL40[cite: 3, 4]
* **Formato:** UDIMM (288 pines)[cite: 4]
* **Tensión de funcionamiento:** 1,25 V (perfil XMP) / 1,10 V (SPD estándar)[cite: 4]
* **Compatibilidad de perfiles:** Intel XMP 3.0[cite: 4]
* **Precio de venta:** 302,99 €[cite: 3]
* **Enlace a la tienda consultada:** [Tienda oficial Corsair](https://www.corsair.com/es/es/p/memory/cmk16gx5m1b5200c40/vengeance-16gb-1x16gb-ddr5-dram-5200mts-c40-memory-kit-black-cmk16gx5m1b5200c40)[cite: 3]

![Módulo RAM Corsair Vengeance DDR5](ddr5_oficial.png)[cite: 6]
![Especificaciones técnicas Corsair DDR5](ddr5_specs.png)[cite: 6]

---

## 2. Comparación de características

### Tabla comparativa

| Característica | Módulo DDR4 | Módulo DDR5 |
| :--- | :--- | :--- |
| **Fabricante y modelo** | Corsair `CMK16GX4M1E3200C16`[cite: 1] | Corsair `CMK16GX5M1B5200C40`[cite: 3] |
| **Capacidad** | 16 GB[cite: 1] | 16 GB[cite: 3, 4] |
| **Velocidad de transferencia** | 3200 MT/s[cite: 1] | 5200 MT/s[cite: 4] |
| **Latencia CAS (CL)** | CL16[cite: 1] | CL40[cite: 3, 4] |
| **Latencia real (ns)** | **10,00 ns** | **15,38 ns** |
| **Formato** | DIMM | UDIMM[cite: 4] |
| **Tensión (XMP)** | 1,35 V | 1,25 V[cite: 4] |
| **Perfiles soportados** | Intel XMP 2.0 | Intel XMP[cite: 4] |
| **Precio de venta** | 194,99 €[cite: 5] | 302,99 €[cite: 3] |

### Cálculo de la latencia real

Aplicando la fórmula:

$$\text{Latencia (ns)} = \frac{\text{CL} \times 2000}{\text{Velocidad (MT/s)}}$$

1. **Cálculo para el módulo DDR4 (3200 MT/s, CL16):**[cite: 5]
   $$\text{Latencia DDR4} = \frac{16 \times 2000}{3200} = \frac{32000}{3200} = \mathbf{10\text{ ns}}$$

2. **Cálculo para el módulo DDR5 (5200 MT/s, CL40):**[cite: 3, 4]
   $$\text{Latencia DDR5} = \frac{40 \times 2000}{5200} = \frac{80000}{5200} \approx \mathbf{15,38\text{ ns}}$$

### Análisis de resultados

* **Mayor velocidad de transferencia:** El módulo **DDR5** ofrece una velocidad considerablemente superior (**5200 MT/s** frente a **3200 MT/s**)[cite: 1, 4], lo que supone un incremento del 62,5 % en ancho de banda teórico.
* **Menor latencia real:** El módulo **DDR4** presenta una menor latencia real (**10 ns** frente a **15,38 ns**), respondiendo más rápido ante peticiones puntuales de acceso a memoria.
* **Diferencias globales:**
  * **Capacidad:** Ambos módulos seleccionados ofrecen 16 GB por módulo[cite: 1, 3, 4], aunque la arquitectura DDR5 permite escalar a densidades mayores por stick en gamas superiores (24 GB, 32 GB, 48 GB o 64 GB).
  * **Velocidad y latencia:** DDR5 compensa el aumento de ciclos de latencia CAS (CL40 frente a CL16)[cite: 1, 4] mediante frecuencias de transferencia mucho más altas[cite: 1, 4] y subcanales internos independientes.
  * **Precio y eficiencia:** El módulo DDR5 resulta más caro (302,99 € frente a 194,99 €)[cite: 3, 5] debido a que integra el circuito de gestión de energía (PMIC) en el propio PCB del módulo[cite: 4] y utiliza una tecnología más reciente, aunque funciona a menor voltaje (1,25 V frente a 1,35 V)[cite: 4].

---

## 3. Configuración Dual Channel

### Capacidad total instalada
* **Equipo con dos módulos DDR4:** $16\text{ GB} \times 2 = \mathbf{32\text{ GB}}$ de memoria RAM total.
* **Equipo con dos módulos DDR5:** $16\text{ GB} \times 2 = \mathbf{32\text{ GB}}$ de memoria RAM total.

### Distribución entre los canales de memoria
Para activar el modo **Dual Channel** en una placa base estándar de 4 ranuras (Canal A: `A1` y `A2`; Canal B: `B1` y `B2`), los dos módulos deben instalarse **en canales distintos** (uno en el Canal A y otro en el Canal B).

Siguiendo las recomendaciones de los fabricantes para evitar interferencias eléctricas y reflexiones de señal en las pistas vacías, se deben poblar primero las ranuras secundarias de cada canal: **`A2` y `B2`** (dejando libres `A1` y `B1`).

### Esquema de instalación en placa base

```text
+-------------------------------------------------------+
|                   ZÓCALO CPU                          |
|                 [ Procesador ]                        |
+-------------------------------------------------------+
       |             |             |             |
   [  A1  ]      [  A2  ]      [  B1  ]      [  B2  ]
   (Vacía)       (MÓDULO 1)    (Vacía)       (MÓDULO 2)
                 [ 16 GB ]                   [ 16 GB ]
   \________ ________/         \________ ________/
            V                           V
         CANAL A                     CANAL B
                 \_____________________/
                            V
                  DUAL CHANNEL ACTIVO
                     (32 GB Totales)