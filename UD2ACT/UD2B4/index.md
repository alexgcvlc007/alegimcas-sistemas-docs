# A4. Análisis de una placa base comercial

## 1. Selección e identificación

| Característica | Valor |
| :--- | :--- |
| **Fabricante y modelo** | ASUS TUF GAMING B650-PLUS WIFI |
| **Factor de forma** | ATX |
| **Chipset** | AMD B650 |
| **Socket** | Socket AM5 |
| **Tecnología de memoria RAM** | DDR5 (Dual Channel, soporte AMD EXPO) |
| **Número de ranuras DIMM** | 4 ranuras DIMM (máx. 256 GB) |
| **Página oficial** | https://www.asus.com/es/motherboards-components/motherboards/tuf-gaming/tuf-gaming-b650-plus-wifi/ |

### Identificación de elementos en la placa base

1. **Socket del procesador:** Socket AM5.
2. **Ranuras de memoria RAM:** 4 ranuras DIMM DDR5.
3. **Ranuras PCIe:** 1x PCIe 4.0/3.0 x16 (CPU), 1x PCIe 4.0/3.0 x16 (modo x4, chipset), 2x PCIe 4.0/3.0 x1.
4. **Conectores M.2:** 3x ranuras M.2 (Key M, compatibles con 2280).
5. **Conectores SATA:** 4x puertos SATA 6Gb/s.
6. **Conectores de alimentación ATX y CPU:** Conector ATX de 24 pines y conectores EPS de 12V (8 + 4 pines) para CPU.
7. **Chipset:** AMD B650 bajo el disipador inferior derecho de la placa.

![Placa base ASUS TUF GAMING B650-PLUS WIFI con componentes numerados del 1 al 7]( placa-identificada.png)

---

## 2. Conectores y ranuras

### Conectores internos

| Elemento | Cantidad |
| :--- | :--- |
| **Ranuras PCIe** | 4 (2x PCIe x16 físicos y 2x PCIe x1) |
| **Conectores M.2** | 3 (M.2_1, M.2_2 y M.2_3) |
| **Conectores SATA** | 4 (SATA 6Gb/s) |
| **Conectores USB internos** | 4 cabezales internos (1x USB 3.2 Gen 1 Type-C, 1x USB 3.2 Gen 1 para 2 puertos, 2x USB 2.0 para 4 puertos) |

### Conectores externos (panel trasero)

| Tipo de conector | Cantidad |
| :--- | :--- |
| **USB 3.2 Gen 2x2 Type-C (20 Gbps)** | 1 |
| **USB 3.2 Gen 2 Type-A (10 Gbps)** | 2 |
| **USB 3.2 Gen 2 Type-C (10 Gbps)** | 1 |
| **USB 2.0 Type-A** | 4 |
| **DisplayPort (1.4)** | 1 |
| **HDMI (2.1)** | 1 |
| **RJ-45 Ethernet (Realtek 2.5Gb)** | 1 |
| **Conectores de antena Wi-Fi (Wi-Fi 6)** | 2 conectores / 1 módulo Wi-Fi |
| **Jacks de audio (3,5 mm)** | 5 |
| **Botón BIOS FlashBack** | 1 |

### Capturas de especificaciones de conectores

![Captura especificaciones internas ASUS TUF GAMING B650-PLUS WIFI](specs-internos.png)

![Captura panel trasero E/S ASUS TUF GAMING B650-PLUS WIFI](specs-panel-trasero.png)

---

## 3. Compatibilidad de componentes

| Componente | Fabricante y modelo | Característica que determina su compatibilidad |
| :--- | :--- | :--- |
| **Procesador** | AMD Ryzen 5 7600X | Socket AM5 y soporte de memoria DDR5 hasta 5200 MT/s nativos |
| **Memoria RAM** | Kingston FURY Beast 32GB (2 × 16 GB) DDR5 6000MT/s CL36 | Formato 288-pin DIMM DDR5, capacidad total 32 GB (2 × 16 GB) dentro del límite de 256 GB y perfil AMD EXPO |
| **SSD M.2 NVMe** | Samsung 990 PRO 1TB PCIe 4.0 NVMe M.2 (2280) | Factor de forma M.2 2280 (Key M) e interfaz PCIe 4.0 x4 NVMe compatible con ranuras M.2 de la placa |

### Comprobación de compatibilidad y capturas

- **Procesador (AMD Ryzen 5 7600X):** Utiliza zócalo **AM5**, coincide con el **Socket AM5** de la placa base y figura en la lista oficial de soporte de CPU de ASUS.
- **Memoria RAM (Kingston FURY Beast 32 GB 2 × 16 GB DDR5):** Es memoria **DDR5** en formato **DIMM**, compatible con las 4 ranuras DDR5 de la placa y con perfiles **AMD EXPO**.
- **Almacenamiento (Samsung 990 PRO 1TB M.2 NVMe):** Formato **M.2 2280** e interfaz **PCIe 4.0 x4 NVMe**, compatible con las ranuras M.2 de la placa base.

![Captura compatibilidad CPU en web oficial ASUS](compat-cpu.png)

![Captura especificaciones memoria RAM Kingston FURY Beast](compat-ram.png)

![Captura especificaciones SSD Samsung 990 PRO](compat-ssd.png)

---

## 4. Documentación consultada

1. **Especificaciones y manual de la placa base:** https://www.asus.com/es/motherboards-components/motherboards/tuf-gaming/tuf-gaming-b650-plus-wifi/techspec/
2. **Lista oficial de procesadores compatibles (Soporte ASUS):** https://www.asus.com/es/motherboards-components/motherboards/tuf-gaming/tuf-gaming-b650-plus-wifi/helpdesk_cpu/
3. **Especificaciones de la memoria RAM:** https://www.kingston.com/es/memory/search?partid=KF560C36BBE2K2-32
4. **Especificaciones del SSD:** https://www.samsung.com/es/memory-storage/nvme-ssd/990-pro-1tb-nvme-pcie-gen-4-mz-v9p1t0bw/