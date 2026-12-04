# ⚽ Balón Inteligente

![Portada](docs/img/portada.jpg)

**Proyecto Regional A** · Aurora Paola Menéndez Machaen

Placa electrónica (PCB) diseñada en **Altium Designer** para un balón de fútbol que mide su propio movimiento. Un **XIAO ESP32-S3** lee un acelerómetro/giroscopio (**MPU-6050**) y un sensor de distancia láser (**VL53L0X**) por I²C y muestra los datos en el monitor serial. Todo funciona con una batería LiPo, un cargador TP4056 y un elevador de voltaje MT3608.

---

## Contenido

- [Componentes](#-componentes)
- [Diseño de la PCB](#-diseño-de-la-pcb)
- [Funcionamiento](#-funcionamiento)
- [Esquema de conexión](#-esquema-de-conexión)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Cómo abrir el proyecto](#-cómo-abrir-el-proyecto)
- [Mejoras futuras](#-mejoras-futuras)
- [Conclusiones](#-conclusiones)

---

## 🧩 Componentes

![Componentes](docs/img/componentes.jpg)

| # | Componente | Función |
|---|---|---|
| 1 | **XIAO ESP32-S3** (Seeed Studio) | Microcontrolador: lee los sensores y procesa los datos |
| 2 | **MPU-6050** | Acelerómetro y giroscopio de 6 ejes |
| 3 | **VL53L0X** | Sensor de distancia por tiempo de vuelo (láser) |
| 4 | **Batería LiPo 3.7 V** | Alimentación portátil |
| 5 | **TP4056** | Cargador de la batería (USB-C) |
| 6 | **MT3608** | Convertidor elevador (boost) para estabilizar el voltaje |
| — | Resistencias SMD 4.7 kΩ (0402) | Pull-up del bus I²C |
| — | Capacitores SMD 100 nF, 4.7 µF y 10 µF (0805) | Desacoplo y filtrado |
| — | Interruptor deslizable SPDT | Encendido / apagado |

La lista completa con designadores está en [`hardware/bom/BOM.csv`](hardware/bom/BOM.csv).

---

## 🛠 Diseño de la PCB

PCB de dos caras: los sensores, el microcontrolador y el MT3608 van en la cara superior; el cargador TP4056 y el MPU-6050 en la inferior.

| | Cara superior | Cara inferior |
|---|---|---|
| **Placa vacía** | ![Top vacía](docs/img/pcb_top_vacia.png) | ![Bottom vacía](docs/img/pcb_bottom_vacia.png) |
| **Con componentes (3D)** | ![Top ensamblada](docs/img/pcb_top_ensamblada.png) | ![Bottom ensamblada](docs/img/pcb_bottom_ensamblada.png) |

---

## ⚙ Funcionamiento

```
 ┌───────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
 │ 01        │     │ 02           │     │ 03           │     │ 04           │
 │ SENSORES  │ ──▶ │ COMUNICACIÓN │ ──▶ │ PROCESAMIENTO│ ──▶ │ RESULTADO    │
 └───────────┘     └──────────────┘     └──────────────┘     └──────────────┘
```

1. **Sensores**: el MPU-6050 registra aceleración y giro; el VL53L0X mide distancia.
2. **Comunicación**: los dos sensores envían sus lecturas al ESP32-S3 por el bus **I²C** (SDA / SCL).
3. **Procesamiento**: el programa del microcontrolador recibe y organiza los datos.
4. **Resultado**: las variables se ven durante las pruebas en el **monitor serial**.

---

## 🔌 Esquema de conexión

```
 Batería LiPo ──▶ TP4056 (carga USB-C) ──▶ OUT+ / OUT- ──▶ SW1 ──▶ MT3608 (boost) ──▶ XIAO ESP32-S3
                                                                                          │ 3V3
                                                                                          ▼
                                              ┌────────── Bus I²C (SDA / SCL) ──────────┐
                                              │   R1, R2 = 4.7 kΩ pull-up a 3V3          │
                                              ▼                                          ▼
                                       MPU-6050 (M1)                              VL53L0X (B1)
```

Redes principales del esquemático: `3V3`, `GND`, `SDA`, `SCL`.

---

## 📁 Estructura del repositorio

```
balon-inteligente/
├── hardware/
│   ├── altium/
│   │   ├── Proyecto Balon Inteligente.PrjPcb   ← abrir este archivo
│   │   ├── Esquematico - Balon.SchDoc
│   │   ├── Balon InteligentePCB1.PcbDoc
│   │   ├── MPU6050.SchLib
│   │   └── MPU6050.PcbLib
│   └── bom/
│       └── BOM.csv
├── firmware/                                    ← código del ESP32-S3
├── docs/
│   ├── Presentacion_Balon_Inteligente.pdf
│   └── img/
├── LICENSE
└── README.md
```

---

## 💻 Cómo abrir el proyecto

1. Instala **Altium Designer** (versión 20 o posterior).
2. Clona el repositorio:
   ```bash
   git clone https://github.com/<tu-usuario>/balon-inteligente.git
   ```
3. Abre `hardware/altium/Proyecto Balon Inteligente.PrjPcb`.

> **Nota sobre librerías:** las librerías del XIAO, el VL53L0X, las terminales TE 284391-2 y el MT3608 se descargaron de los fabricantes y no están en este repositorio. Las huellas ya vienen incluidas dentro del `.SchDoc` y el `.PcbDoc`, así que el diseño abre y se ve completo. Solo si quieres editar esos símbolos tendrás que descargar las librerías de nuevo.

---

## 🚀 Mejoras futuras

| Área | Mejora |
|---|---|
| **Diseño** | Integrar todos los componentes en una sola cara para reducir el cableado externo y mejorar la distribución de las conexiones. |
| **Alimentación** | Un sistema autónomo que integre bien la batería, el regulador de voltaje y el interruptor, para tener un suministro estable. |
| **Comunicación** | Transmitir los datos por **Bluetooth** en lugar del cable USB al monitor serial. |

---

## 📝 Conclusiones

- Cada avance representa una oportunidad de mejora.
- Todo proceso requiere tiempo, dedicación y paciencia.
- Si cumple su función, no requiere modificaciones.
- La estética no siempre garantiza la funcionalidad.

---

## 👩‍💻 Autora

**Aurora Paola Menéndez Machaen**: Proyecto Regional A, 2026.

Licencia [MIT](LICENSE).
