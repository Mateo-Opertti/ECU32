# ECU32

**ECU universal para vehículos de 12 / 24 V basada en STM32G491**
Proyecto Integrador 3 · Ingeniería en Electrónica · Universidad ORT Uruguay
Santiago Acosta · Mateo Opertti

<h2 align="center"><a href="#pinout">Ver pinout</a></h2>

<p align="center">
  <a href="hardware/schematic/ECU32_Schematic.pdf"><b>Esquemático</b></a> ·
  <a href="hardware/pcb/ECU32_PCB_Layout.pdf"><b>PCB Layout</b></a> ·
  <a href="docs/manual/Manual_de_Usuario_ECU32.pdf"><b>Manual de usuario</b></a> ·
  <a href="#galería"><b>Fotos reales</b></a>
</p>

<p align="center">
  <img src="docs/images/renders/ecu32-3d.png" alt="Render 3D de ECU32" width="700">
</p>

ECU32 es una **ECU universal** para vehículos de 12 / 24 V: una placa de propósito general con CAN FD, LIN, entradas y salidas digitales y analógicas protegidas, y conectividad Wi-Fi/BLE. Se adapta a cada aplicación desde el firmware. Está pensada para el entorno automotriz, componentes AEC-Q100/Q200 y protecciónes contra transitorios ISO 16750-2 (cold crank y load dump).

---

## Contenido

- [Características](#características)
- [Diagrama de bloques](#diagrama-de-bloques)
- [Hardware](#hardware)
- [Gabinete](#gabinete)
- [Conectores](#conectores)
- [Pinout](#pinout)
- [Firmware](#firmware)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Galería](#galería)
- [Estado del proyecto](#estado-del-proyecto)

---

## Características

| | |
|---|---|
| **MCU** | STM32G491VCT6: Cortex-M4F a 170 MHz, 256 KB de flash, LQFP100 |
| **Alimentación** | 12 V o 24 V nominal, con protección de polaridad inversa y sobretensión y TVS para load dump |
| **CAN FD** | 2 canales con terminación partida conmutable y wake-up por bus |
| **LIN** | 1 canal, con pull-up de master conmutable |
| **E/S digitales** | 4 DI y 4 DO protegidas, a través de un buffer con habilitación por grupo |
| **Entradas analógicas** | 4 canales con divisor, filtro RC, clamp y buffer op-amp |
| **Monitor de batería** | V_BAT medida por el ADC3 |
| **Conectividad** | Zócalo para ESP32-DEVKIT-V1 (Wi-Fi/BLE) conectado por UART |
| **Debug** | JTAG/SWD de 20 pines (ST-LINK, J-Link) |
| **PCB** | 2 capas, ~150 × 150 mm, fabricada en JLCPCB |

---

## Diagrama de bloques

```mermaid
flowchart LR
    BAT["J7 Batería 12 / 24 V"] --> PROT["Fusible + TVS<br/>LM74720-Q1<br/>ideal diode"]
    PROT --> BUCK["Buck AP64202<br/>5 V"]
    BUCK --> LDO["LDO TLE42744<br/>3,3 V"]
    PROT -. BAT_MON .-> MCU

    LDO --> MCU["STM32G491VCT6"]

    MCU <--> CAN["TCAN1046AV-Q1<br/>CAN FD ×2"]
    MCU <--> LIN["TLIN4029A-Q1<br/>LIN"]
    MCU <--> BUF["SN74LV244A<br/>4 DI / 4 DO"]
    AIN["4 entradas<br/>analógicas"] --> OPA["TLV9164<br/>buffer"] --> MCU
    MCU <--> ESP["ESP32 DevKit<br/>Wi-Fi / BLE"]
    JTAG["J2 JTAG/SWD"] <--> MCU

    CAN <--> J3["J3 CAN1 / CAN2 / LIN"]
    LIN <--> J3
    BUF <--> J1["J1 E/S digitales"]
```

---

## Hardware

| Bloque | Componente | Notas |
|---|---|---|
| Protección de entrada | F1, SMBJ58A + SMBJ28A, LM74720-Q1 + BUK7K15-80E | TVS en anti-serie e ideal diode con corte por OV (≈ 35 V) |
| Buck 5 V | AP64202QSP-13 | Versión automotriz (AEC-Q100) |
| LDO 3,3 V | TLE42744GS-V33 | |
| MCU | STM32G491VCT6 | HSE de 16 MHz, LSE de 32,768 kHz |
| CAN FD | TCAN1046AVDYYRQ1 | VIO = 3,3 V; ESD con ESD2CAN36-Q1 |
| LIN | TLIN4029A-Q1 | Se maneja con el modo LIN del USART3 |
| E/S digitales | SN74LV244A | Por canal: R serie, zener, Schottky y TVS |
| Entradas analógicas | TLV9164 (seguidor) | Divisor y filtro RC distintos por canal (ver Pinout) y clamps BAS40 |
| Wi-Fi / BLE | ESP32-DEVKIT-V1 (zócalo) | Se alimenta desde 5 V a través de un Schottky |

El esquemático tiene 7 hojas, una por bloque: STM32, GPIOs, alimentación, CAN, LIN, entradas analógicas y ESP32. Está todo en [`hardware/schematic/ECU32_Schematic.pdf`](hardware/schematic/ECU32_Schematic.pdf). El layout (top y bottom) está en [`hardware/pcb/ECU32_PCB_Layout.pdf`](hardware/pcb/ECU32_PCB_Layout.pdf) y el modelo 3D en [`hardware/3d/ECU32.step`](hardware/3d/ECU32.step).

---

## Gabinete

La placa se protege con tapas de acrílico superior e inferior, sostenidas por separadores impresos en 3D con insertos roscados M2 que pasan por los agujeros de Ø 5 mm de la PCB. Evitan cortocircuitos accidentales al manipular la placa energizada. El modelo y las medidas están en [`hardware/enclosure/`](hardware/enclosure/).

---

## Conectores

| Ref. | Función | Pines |
|---|---|---|
| J7 | Alimentación (batería) | 2 |
| J3 | CAN1, CAN2 y LIN | 5 |
| J1 | E/S digitales | 8 |
| J4 | Entradas analógicas | 4 |
| J2 | JTAG/SWD (ARM de 20 pines) | 20 |
| U9 | Zócalo para el ESP32 DevKit | 30 |
| J? | Header 2×10 con los GPIO libres del ESP32 (designador sin asignar en el esquemático) | 20 |

**J1, pines de la bornera:**

| Pin STM32 | E0 | B9 | C12 | C10 | E5 | E1 | D2 | C11 |
|---|---|---|---|---|---|---|---|---|
| Señal | DO2 | DO1 | DO4 | DO3 | DI1 | DI2 | DI3 | DI4 |

**J3, CAN y LIN:**

| Pin STM32 (TX / RX) | D8 / D9 | B6 / B5 | B6 / B5 | A12 / A11 | A12 / A11 |
|---|---|---|---|---|---|
| Señal | LIN | CAN2_L | CAN2_H | CAN1_H | CAN1_L |

Las columnas siguen el orden físico de cada bornera. Las señales de J1 pasan por el buffer U5, y las de J3 por un transceptor (U7 para LIN, U6 para CAN): en J3 cada columna indica los pines TX / RX del micro para ese bus.

**J4, entradas analógicas:**

| Pin J4 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Serigrafía (pin STM32) | B11 | A1 | C1 | A0 |
| Señal | AN1 | AN2 | AN3 | AN4 |
| Rango | 0 – 3,3 V | 0 – 5 V | 0 – 12 V | 0 – 24 V |

**J7, alimentación:** pin 1 = VBAT y pin 2 = GND.

**Llaves de configuración:** SW2 y SW4 conectan la terminación de cada bus CAN, y SW3 conecta el pull-up de master LIN.

---

## Pinout

### Niveles de tensión por conector

| Conector | Señales | Nivel de trabajo | Protección |
|---|---|---|---|
| J7 | VBAT, GND | 12 V o 24 V nominal | Fusible, TVS en anti-serie, corte por sobretensión (≈ 35 V) y protección de polaridad inversa |
| J1 | DI1 – DI4 | **3,3 V, 12 V o 24 V**, según el jumper (ver abajo) | 4,7 kΩ en serie, zener de 4,7 V, Schottky y TVS de 36 V |
| J1 | DO1 – DO4 | Salida lógica de 3,3 V a través de 4,7 kΩ (señal, no potencia) | Zener de 4,7 V, Schottky y TVS de 36 V |
| J4 | AN1 (B11) | 0 – 3,3 V | Divisor resistivo y filtro RC, clamps Schottky a 3,3 V y GND, y TVS de 36 V |
| J4 | AN2 (A1) | 0 – 5 V | Ídem |
| J4 | AN3 (C1) | 0 – 12 V | Ídem |
| J4 | AN4 (A0) | 0 – 24 V | Ídem |
| J3 | CAN1, CAN2 | Niveles CAN FD estándar | ESD2CAN36-Q1 por bus |
| J3 | LIN | Nivel de batería (bus LIN estándar) | Propia del TLIN4029A-Q1 |

### Selección de tensión de las entradas digitales

Cada entrada digital tiene, cerca de J1, una columna de jumpers con tres posiciones: **3V3**, **12V** y **24V**. La serigrafía de cada columna indica el pin del MCU:

| Columna (serigrafía) | C11 | D2 | E1 | E5 |
|---|---|---|---|---|
| Entrada | DI4 | DI3 | DI2 | DI1 |

| Jumper | Divisor (4,7 kΩ en serie +) | Tensión en el buffer a fondo de escala |
|---|---|---|
| **3V3** | sin resistencia a GND | 3,3 V (entrada directa) |
| **12V** | 1,5 kΩ a GND | 12 V → 2,90 V |
| **24V** | 680 Ω a GND | 24 V → 3,03 V |

Poné **un solo jumper por canal**. Las entradas están protegidas por el zener de 4,7 V aunque el jumper no coincida con la tensión aplicada, pero la lectura sólo es correcta si la posición del jumper corresponde a la señal.

### Entradas y salidas digitales

Cada pin de J1 está unido a un pin del STM32 a través del buffer U5, que es unidireccional: **las DI sólo pueden ser entradas y las DO sólo salidas.** La serigrafía junto a J1 usa el nombre del pin del STM32 (E5, E1, D2, C11, B9, E0, C10, C12). Funciones alternativas según el datasheet DS13122 (Table 12); sólo se listan las que funcionan en el sentido del buffer.

**Entradas digitales**

| Señal | Pin J1 | Pin STM32 (serigrafía) | Pin LQFP100 | Estructura I/O | Funciones alternativas | EXTI | Notas |
|---|---|---|---|---|---|---|---|
| DI1 | 5 | PE5 (E5) | 4 | FT | TIM3_CH4 (AF2, captura) | EXTI5 | |
| DI2 | 6 | PE1 (E1) | 98 | FT | USART1_RX (AF7), TIM17_CH1 (AF4, captura), TIM20_CH4 (AF6, captura) | EXTI1 | RX de USART1 junto con DO2. La usa la consola CP2102 del firmware de pruebas |
| DI3 | 7 | PD2 (D2) | 84 | FT | UART5_RX (AF5), TIM3_ETR (AF2, conteo de pulsos), TIM8_BKIN (AF4) | EXTI2 | RX de UART5 junto con DO4. TIM8_BKIN corta por hardware las PWM de TIM8 |
| DI4 | 8 | PC11 (C11) | 80 | FT_f | UART4_RX (AF5), SPI3_MISO (AF6) | EXTI11 | RX de UART4 junto con DO3; MISO de SPI3 |

**Salidas digitales**

| Señal | Pin J1 | Pin STM32 (serigrafía) | Pin LQFP100 | Estructura I/O | Funciones alternativas | Notas |
|---|---|---|---|---|---|---|
| DO1 | 2 | PB9 (B9) | 96 | FT_f | TIM8_CH3 (AF10), TIM4_CH4 (AF2), TIM17_CH1 (AF1), TIM1_CH3N (AF12), IR_OUT (AF6), COMP2_OUT (AF8) | PWM. Sirve de CS por GPIO para SPI3 |
| DO2 | 1 | PE0 (E0) | 97 | FT | USART1_TX (AF7), TIM16_CH1 (AF4), TIM20_CH4N (AF3) | TX de USART1 junto con DI2 (consola del firmware de pruebas). Sirve de CS por GPIO para SPI3 |
| DO3 | 4 | PC10 (C10) | 79 | FT | UART4_TX (AF5), SPI3_SCK (AF6), TIM8_CH1N (AF4) | TX de UART4 junto con DI4; SCK de SPI3. PWM probada a 500 kHz |
| DO4 | 3 | PC12 (C12) | 81 | FT | UART5_TX (AF5), SPI3_MOSI (AF6), TIM8_CH3N (AF4) | TX de UART5 junto con DI3; MOSI de SPI3 |

| Habilitación (activa en bajo) | Pin STM32 | Controla |
|---|---|---|
| 1/OE | PE8 | DO1 – DO4 |
| 2/OE | PE10 | DI1 – DI4 |

Las /OE son **activas en bajo**: para habilitar un grupo hay que poner su pin en **0** (en 1 el grupo queda deshabilitado, en alta impedancia). Las dos tienen pull-up a 3,3 V, así que al reset, y hasta que el firmware las baje, el buffer queda deshabilitado.

- **SPI3** funciona sólo como maestro (SCK y MOSI salen por DO, MISO entra por DI) y comparte pines con UART4 y con UART5_TX.
- Funciones del pin que **no** se pueden usar por J1: I2C (I2C3_SDA en PC11, I2C1_SDA en PB9), porque necesita una línea bidireccional open-drain y el buffer es unidireccional; los canales TIMx_CHxN en las DI (son salidas) y los ETR en las DO (son entradas); USART3_TX/RX (PB9, PC10, PC11), porque USART3 lo usa el LIN en PD8/PD9; FDCAN1_TX en PB9, porque FDCAN1 ya está en PA12.
- Para UART o cualquier señal de 3,3 V en una DI, el jumper de ese canal tiene que estar en 3V3. En 12V o 24V, el divisor deja la señal por debajo del umbral de alto.
- Las DO tienen 4,7 kΩ en serie: sirven para señal (UART, SPI, PWM, probado a 500 kHz en PC10), no para potencia.
- Los EXTI de las cuatro DI (5, 1, 2 y 11) son líneas distintas, así que se pueden usar las cuatro interrupciones a la vez.

### Entradas analógicas

| Señal | Serigrafía | Pin J4 | Canal ADC | Rango |
|---|---|---|---|---|
| AN1 | B11 | 1 | ADC12_IN14 | 0&nbsp;–&nbsp;3,3&nbsp;V |
| AN2 | A1 | 2 | ADC12_IN2 | 0&nbsp;–&nbsp;5&nbsp;V |
| AN3 | C1 | 3 | ADC12_IN7 | 0&nbsp;–&nbsp;12&nbsp;V |
| AN4 | A0 | 4 | ADC12_IN1 | 0&nbsp;–&nbsp;24&nbsp;V |

**Divisor y filtro de cada canal**

| Señal | R serie | R a GND | C filtro | Factor | Fondo de escala | Corte del filtro |
|---|---|---|---|---|---|---|
| AN1 | R36&nbsp;=&nbsp;56&nbsp;kΩ | R35&nbsp;=&nbsp;1&nbsp;MΩ | C32&nbsp;=&nbsp;1&nbsp;nF | 1,056 | 3,48&nbsp;V | 3,0&nbsp;kHz |
| AN2 | R28&nbsp;=&nbsp;56&nbsp;kΩ | R33&nbsp;=&nbsp;82&nbsp;kΩ | C1&nbsp;=&nbsp;1&nbsp;nF | 1,683 | 5,55&nbsp;V | 4,8&nbsp;kHz |
| AN3 | R40&nbsp;=&nbsp;150&nbsp;kΩ | R39&nbsp;=&nbsp;39&nbsp;kΩ | C34&nbsp;=&nbsp;1&nbsp;nF | 4,846 | 16,0&nbsp;V | 5,1&nbsp;kHz |
| AN4 | R37&nbsp;=&nbsp;150&nbsp;kΩ | R38&nbsp;=&nbsp;18&nbsp;kΩ | C33&nbsp;=&nbsp;2,2&nbsp;nF | 9,333 | 30,8&nbsp;V | 4,5&nbsp;kHz |

Factor = (R serie + R a GND) / R a GND: la tensión en el conector es la del pin del MCU multiplicada por el factor. Fondo de escala = 3,3 V × factor. La serigrafía de la placa junto a J4 usa el nombre del pin del STM32 (B11, A1, C1, A0).

### CAN FD

| Señal | CAN1 | CAN2 |
|---|---|---|
| TX | PA12 (FDCAN1_TX, AF9) | PB6 (FDCAN2_TX, AF9) |
| RX | PA11 (FDCAN1_RX, AF9) | PB5 (FDCAN2_RX, AF9) |
| STB (alto = standby) | PD14 | PD15 |
| Wake-up | PE6 (WKUP3) | PC13 (WKUP2) |

### LIN

| Señal | Pin STM32 | Función |
|---|---|---|
| TXD | PD8 | USART3_TX (AF7) |
| RXD | PD9 | USART3_RX (AF7) |
| EN | PD10 | GPIO; pull-down, así que arranca en sleep |

### ESP32

| Señal ESP32 | Pin STM32 | Función |
|---|---|---|
| RX2 | PD5 | USART2_TX (AF7) |
| TX2 | PD6 | USART2_RX (AF7) |
| D4 | PD4 | GPIO |
| D18 | PD3 | GPIO |
| EN | PE7 | GPIO open-drain |

### Internos, relojes y debug

| Función | Pin STM32 |
|---|---|
| Monitor de batería (V_BAT = 21,8 × V_PE9) | PE9 (ADC3_IN2) |
| LED1 (DS1) | PF9 |
| LED2 (DS2) | PF10 |
| HSE 16 MHz | PF0 / PF1 |
| LSE 32,768 kHz | PC14 / PC15 |
| JTAG / SWD | PA13, PA14, PA15, PB3, PB4 |
| BOOT0 | PB8 |
| Pull-down UCPD (deshabilita el *dead battery*) | PA9, PA10 |

---

## Firmware

Las pruebas están en [`firmware/`](firmware/), escritas a nivel de registros (sin HAL). Se graba un único firmware, [`Universal.c`](firmware/Apps/Universal.c), igual en las dos placas. Tiene las pruebas de bring-up y todo lo necesario para ejecutar el plan de pruebas: el comando `plan` indica qué correr para cada prueba (DIG, AI, COM, INT, EXT, ESP).

La prueba se elige desde una terminal serie (USART1 por J1, con un adaptador USB-UART). La placa esclava se maneja entera desde la maestra por CAN2: `esclava <comando>` ejecuta cualquier comando en la esclava y su salida aparece en la consola de la maestra. La lista para tildar está en [`CHECKLIST_PRUEBAS.md`](firmware/CHECKLIST_PRUEBAS.md) y en el [Issue #1](https://github.com/Mateo-Opertti/ECU32/issues/1).

Los programas sueltos de cada prueba siguen en [`Apps/legacy/`](firmware/Apps/legacy/).

| Prueba | Qué prueba | Cómo se ve que funciona |
|---|---|---|
| `leds` | LED1 (PF9) y LED2 (PF10) | Parpadean cada 500 ms |
| `digital` | Entrada DI4 (PC11) | Verde en alto, rojo en bajo |
| `salidas` | Salida DO3 (PC10) | Salida en alto y LED verde |
| `loopback` | Lazo salida DO3 → entrada DI4 | La consola informa OK o FALLA en cada lectura |
| `adc` | AN1 – AN4 (ADC1) | Tensión por la consola y LEDs por umbral. `an_mv[]` es la tensión en el pin del MCU: para obtener la del conector J4 hay que multiplicarla por el factor de cada canal (ver [Entradas analógicas](#entradas-analógicas)) |
| `pwm` | PWM de 500 kHz por PC10 (TIM8_CH1N) | Duty ajustable con el comando `duty` |
| `esp32` | USART2 hacia la ESP32 del zócalo | El LED de la ESP32 sigue al verde |
| `can_fd` | FDCAN1 → FDCAN2, 500 kbit/s / 2 Mbit/s, 64 bytes | Verde alterna con cada trama correcta |
| `can_maestro` / `can_esclavo` | CAN FD entre dos placas por CAN1 | Verde o juego de luces con cada trama correcta |
| `wakeup` | Despertar desde Standby por CAN1 o CAN2 | Rojo 3 s, se duerme; despierta con el verde cada 250 ms |
| `lin_maestro` / `lin_esclavo` | LIN 2.x a 19200 baud entre dos placas | Verde alterna con cada trama correcta |

En el [README del firmware](firmware/README.md) están los comandos, las conexiones de cada prueba, el protocolo CAN2 y cómo compilar y grabar.

**Herramientas:** VS Code con la extensión STM32Cube (CMake + Ninja, GCC 14.3.1) y un ST-LINK conectado a J2. La placa no tiene USB propio; siempre se alimenta por J7.

### Notas de arranque

Puntos que hay que configurar sí o sí en el código de inicialización:

1. **Debug:** dejar el JTAG completo habilitado (PA15, PB3 y PB4 están cableados a J2).
2. **Relojes:** los programas de prueba usan el HSI16 por defecto. Para la aplicación final están el HSE de 16 MHz (que ya usa `CAN_FD.c`) y el LSE de 32,768 kHz; si el LSE no arranca, ajustar `LSEDRV`.
3. **Buffer de E/S y consola:** PE8 y PE10 arrancan en alto. La consola (USART1) pasa por U5, así que el orden es: DO1 (PB9), DO3 (PC10) y DO4 (PC12) como salidas en bajo; USART1 habilitado (UE, TE, RE) con PE0/PE1 en AF7, para que el TX quede en reposo en alto; bajar PE8 (1/OE) y después bajar PE10 (2/OE). Desde ahí los /OE quedan en bajo: ninguna prueba los vuelve a subir.
4. **CAN:** poner PD14 y PD15 en bajo para sacar los transceptores de standby.
5. **LIN:** poner PD10 en alto antes de transmitir. USART3 en modo LIN (`LINEN`).
6. **ESP32:** manejar PE7 como open-drain, porque el DevKit ya tiene su propio pull-up en EN.
7. **Wake-up por CAN:** WKUP3 (PE6) desde CAN1 y WKUP2 (PC13) desde CAN2.

---

## Estructura del repositorio

```
ECU32/
├── hardware/
│   ├── altium/            Esquemáticos editables de Altium (.SchDoc)
│   ├── schematic/         Esquemático en PDF (7 hojas) + netlist PI_3.NET
│   ├── pcb/               Layout en PDF (top y bottom)
│   ├── 3d/                Modelo 3D de la placa (STEP)
│   ├── enclosure/         Separadores impresos en 3D para el gabinete (STL)
│   ├── fabrication/       Gerbers y NC Drill enviados a JLCPCB (zip)
│   └── bom/               BOM (CSV y Excel)
├── firmware/              Proyecto CMake (STM32Cube para VS Code)
│   ├── Apps/              Programas de prueba, uno por periférico
│   ├── Src/               main.c (selector de programa), startup y syscalls
│   └── cmake/             Toolchain y flags
├── docs/
│   ├── images/
│   │   ├── diagrams/      Diagrama de bloques inicial (PNG + fuente .cddx)
│   │   ├── renders/       Renders 3D
│   │   ├── pcb/           Capturas del layout
│   │   └── photos/        Fotos de la placa armada y del separador
│   ├── manual/            Manual de usuario (PDF)
│   └── reports/           Anteproyecto (informe final pendiente)
└── README.md
```

---

## Galería

| Placa armada (top) | Placa armada (bottom) |
|---|---|
| ![Placa armada, top](docs/images/photos/ecu32-assembled-top.jpg) | ![Placa armada, bottom](docs/images/photos/ecu32-assembled-bottom.jpg) |

| Placa en el gabinete (top) | Placa en el gabinete (bottom) |
|---|---|
| ![Placa en el gabinete, top](docs/images/photos/ecu32-enclosure-top.jpg) | ![Placa en el gabinete, bottom](docs/images/photos/ecu32-enclosure-bottom.jpg) |

**[Ver el video de la placa](docs/images/photos/ecu32-video.mp4)**

![Render 3D de ECU32](docs/images/renders/ecu32-3d.png)

| Layout top | Layout bottom |
|---|---|
| ![Layout top](docs/images/pcb/ecu32-layout-top.png) | ![Layout bottom](docs/images/pcb/ecu32-layout-bottom.png) |

---

## Estado del proyecto

| Etapa | Estado |
|---|---|
| Esquemático | Terminado |
| PCB layout | Terminado, fabricado por JLCPCB en octubre de 2026 |
| Componentes | Recibidos |
| Armado | Dos placas armadas (A y B) |
| Gabinete | Separadores impresos en 3D |
| Bring-up | Terminado: todas las interfaces funcionaron en los ensayos |
| Ensayos de protección | ±32 V en todos los terminales de E/S y bus sin daño (salvo líneas del ESP32, excluidas) |
| Criterios de éxito | 21 de 25 cumplidos, 1 parcial, 3 no cumplidos (CE-05, CE-13, CE-16) |
| Firmware | Programas de prueba por periférico |
| Manual de usuario | [Terminado](docs/manual/Manual_de_Usuario_ECU32.pdf) |
| Entrega final | Entregado el 30/11/2026 |

---

## Equipo

Diseñado y desarrollado en conjunto por:

- **Santiago Acosta**
- **Mateo Opertti**

Proyecto Integrador 3, Universidad ORT Uruguay, 2026.
