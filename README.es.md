# PYNQBoy: la Game Boy original recreada en hardware en la PYNQ-Z2

🇬🇧 [English version](README.md)

**PYNQBoy** recrea la **Game Boy** original de Nintendo (DMG-01, 1989) en la lógica programable de la placa **TUL PYNQ-Z2** (Zynq XC7Z020). No emula la consola por software: la CPU SM83, la PPU (vídeo), la APU (sonido), el temporizador, las interrupciones y el mapa de memoria se describen como hardware en **SystemVerilog** y funcionan en la FPGA, lo más fieles posible a la temporización original.

El diseño es **bare metal** (sin sistema operativo). El ARM Cortex-A9 del Zynq no emula nada: solo hace de controlador del sistema alrededor de la consola:

- **Cargar el juego** (el «cartucho») desde la tarjeta microSD a la memoria.
- **Inicializar periféricos** que son tediosos de configurar desde lógica: la secuencia de arranque del LCD y el códec de audio ADAU1761 por I²C.
- **Depurar en la placa real**: registros por AXI-Lite para parar la CPU, avanzar instrucción a instrucción, leer sus registros y poner puntos de ruptura.

Salida de vídeo prevista, desde un único framebuffer:

- **HDMI** a 640×480 y 60 Hz, con escalado entero ×3 (480×432), para probar con comodidad.
- **Una pantalla LCD** conectada a los conectores de la placa (el panel está por elegir).

> **Estado del proyecto: recién empezado.** De momento el repositorio contiene la documentación de referencia. El código se irá añadiendo paso a paso según se alcance cada hito.

## Documentación

| Documento | Castellano | English |
|---|---|---|
| Infografía: la Game Boy DMG por dentro (bloques, siglas, buses, mapa de memoria, registros; 2 láminas) | [Infografia_GameBoy_DMG_ES.pdf](docs/Infografia_GameBoy_DMG_ES.pdf) | [GameBoy_DMG_Infographic_EN.pdf](docs/GameBoy_DMG_Infographic_EN.pdf) |

## Hoja de ruta

Cada hito se apoya en el anterior, empezando por pasos muy sencillos tipo «Hola mundo».

| N.º | Hito | Estado |
|---|---|---|
| 0 | Barras de color por HDMI: generador de temporización de vídeo y codificador TMDS | Pendiente |
| 1 | Framebuffer de 160×144 a 2 bits en BRAM, mostrado por HDMI con escalado ×3 | Pendiente |
| 1b | El mismo framebuffer en el LCD | Pendiente |
| 2 | Esqueleto de la CPU SM83: búsqueda, decodificación y unas pocas instrucciones | Pendiente |
| 3 | Juego de instrucciones completo, por grupos (cargas, ALU, saltos y pila, prefijo `CB`, `DAA`) | Pendiente |
| 4 | Bus y mapa de memoria; las ROMs de test `cpu_instrs` de Blargg pasan en simulación | Pendiente |
| 5 | Interrupciones y temporizador (`instr_timing`, tests de mooneye) | Pendiente |
| 6 | PPU: fondo, ventana, sprites, `STAT`/`LY`, DMA de OAM (`dmg-acid2`) | Pendiente |
| 7 | Joypad | Pendiente |
| 8 | MBC1 y ROMs grandes (DDR por AXI HP) | Pendiente |
| 9 | APU y sonido por el códec ADAU1761 | Pendiente |

## Decisiones de diseño

- **SystemVerilog, subconjunto sintetizable.** `enum` para las máquinas de estados, `always_ff`/`always_comb`, `struct packed` y `unique case`. Las clases y demás construcciones no sintetizables quedan fuera del RTL.
- **Un reloj rápido y habilitaciones de reloj.** Los 4,194304 MHz del original se obtienen como pulsos de habilitación a partir de un reloj más rápido generado por el MMCM, nunca como un reloj derivado por lógica.
- **Precisión de ciclo M desde el principio.** Cada instrucción es una secuencia de ciclos M con como mucho un acceso a memoria cada uno, como en el SM83 real.
- **La PPU no sabe nada de pantallas.** Escribe en un framebuffer de doble puerto, y cada salida (HDMI y LCD) tiene su propio lector en su propio dominio de reloj.
- **Simulación con Verilator** (lo bastante rápido para ejecutar ROMs de test completas) y xsim para los bloques pequeños.
- **Sin la boot ROM de Nintendo.** El diseño arranca en `0x0100` con los registros cargados con sus valores posteriores al arranque, o usa una boot ROM libre.

## Estructura

```
docs/       Documentación de referencia en PDF (castellano e inglés)
```

Previsto a medida que crezca el proyecto: `rtl/` (SystemVerilog), `tb/` (testbenches), `sim/` (Verilator), `vivado/` (restricciones y block design), `sdk/` (código C del sistema de procesamiento) y `figures/`.

## Hardware y herramientas

- Placa TUL PYNQ-Z2, tarjeta microSD, monitor HDMI y una pantalla LCD (por elegir)
- Vivado 2018.2 y Xilinx SDK 2018.2
- Verilator para la simulación
- ROMs de test: Blargg (`cpu_instrs`, `instr_timing`), mooneye-test-suite y `dmg-acid2`

**No se incluyen juegos comerciales ni la boot ROM de Nintendo.** Usa ROMs homebrew o de test libres, o copias de cartuchos que tengas.

## Trabajos relacionados

Recrear la Game Boy en una FPGA ya se ha hecho antes, en muchas placas. En la PYNQ-Z2 en concreto se han encontrado estos proyectos públicos:

- **[gameboy-fpga](https://github.com/elipsitz/gameboy-fpga)**, de Eli Lipsitz (2023, descrito en [Building an FPGA Game Boy emulator](https://eli.lipsitz.net/posts/fpga-gameboy-emulator/)): CPU, PPU y APU en la FPGA, escritas en Chisel, con salida HDMI y soporte para cartuchos reales. Funciona bajo Linux de PYNQ, con un overlay de Python que carga las ROMs y lee el mando.
- **[augustye/gameboy](https://github.com/augustye/gameboy)**: un emulador en C sintetizado con síntesis de alto nivel (HLS) y controlado desde un overlay de Python de PYNQ, orientado al aprendizaje por refuerzo; su salida es una animación GIF.

Otros núcleos conocidos en otras placas son el núcleo de Game Boy de MiSTer/MiST, [VerilogBoy](https://github.com/zephray/VerilogBoy) y [FPGABoy](https://github.com/trun/fpgaboy).

Lo que aporta PYNQBoy es la combinación de un **diseño bare metal sin Linux ni PYNQ**, una SM83 escrita desde cero en **SystemVerilog a mano**, **dos salidas de vídeo simultáneas** (HDMI y LCD), un **reparto hardware/software** claro con el sistema de procesamiento como controlador y depurador, y una **documentación paso a paso bilingüe** (castellano e inglés) para que cualquiera pueda seguir y reproducir el proceso.

## Contexto

Proyecto personal desarrollado mientras curso el Máster Multinacional en Microelectrónica de la Universitat de València. No forma parte de ningún trabajo de asignatura. La PYNQ-Z2 es la placa que se usa en la asignatura de Sistemas Embebidos del máster, y los objetivos son aprender a hacer un emulador en hardware y practicar paso a paso el codiseño hardware/software.

## Autoría y origen del material

El diseño, el código y las decisiones son obra del autor. La documentación describe el hardware de la Game Boy con redacción y maquetación propias, a partir de la documentación pública de la comunidad (Pan Docs y la *Game Boy: Complete Technical Reference* de Gekkio); no se reutiliza código de otros núcleos.

## Uso de inteligencia artificial

En este proyecto se usa un asistente de IA (Claude, de Anthropic) **como consultor y para la documentación**, no para escribir el código:

- **Consulta:** explicar la arquitectura de la Game Boy, proponer la hoja de ruta y las decisiones de diseño, señalar referencias y ROMs de test, y revisar los diseños y el código del autor cuando este lo pide.
- **Documentación:** preparar la infografía y los documentos de referencia, redactar los README y preparar y subir el material a GitHub.
- **Código:** el código SystemVerilog y C lo escribe el autor, paso a paso. La IA puede revisarlo y sugerir correcciones, pero no lo escribe.

**Por qué uso IA.** Trabajar con un asistente de IA me permite llegar a sitios a los que no llegaría solo, o al menos no en tan poco tiempo. Lo veo como un exoesqueleto para el cerebro: la diferencia entre labrar con azada o con tractor. El tractor no decide qué sembrar ni dónde; esas decisiones, la ejecución del trabajo en las herramientas reales y la responsabilidad del resultado siguen siendo mías. Por eso indico siempre qué partes de mi trabajo se han hecho con ayuda de IA: no pretendo adueñarme del trabajo de la IA ni hacerlo pasar por mío.

## Licencia

- **Código** (SystemVerilog, testbenches, restricciones, scripts y C): [Apache 2.0](LICENSE). Conserva el fichero [NOTICE](NOTICE) en cualquier redistribución.
- **Documentación y figuras** (`docs/`, `figures/`): [CC BY 4.0](LICENSE-docs).

Game Boy y Nintendo son marcas de Nintendo Co., Ltd. Este es un proyecto independiente, sin relación con Nintendo, AMD/Xilinx ni TUL, que no lo patrocinan ni lo respaldan. Con este proyecto no se distribuye la boot ROM de Nintendo, ni ROMs de juegos, ni otros datos de juegos protegidos por derechos de autor. Todo se proporciona «tal cual», sin garantía de ningún tipo.

## Cómo citar

> Sanchis Muñoz, J. (2026). *PYNQBoy: la Game Boy original recreada en hardware en la PYNQ-Z2.* https://github.com/ikn00s/PYNQBoy

Ver también [CITATION.cff](CITATION.cff).

## Autor

**Javier Sanchis Muñoz** · javio@javio.org · [github.com/ikn00s](https://github.com/ikn00s)
