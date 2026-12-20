# PYNQBoy: el chip de la Game Boy original, traducido de su silicio a la PYNQ-Z2

🇬🇧 [English version](README.md)

**PYNQBoy** recrea la **Game Boy** original de Nintendo (DMG-01, 1989) en la lógica programable de la placa **TUL PYNQ-Z2** (Zynq XC7Z020), siguiendo lo más fielmente posible la arquitectura del hardware real.

No es un emulador por software ni un diseño libre en hardware «que se comporta como» una Game Boy. El punto de partida es **el propio chip DMG-CPU B**, tal y como lo ha reconstruido la comunidad a partir de fotografías de su silicio (Furrtek, msinger y otros): sus bloques, sus buses, sus señales internas y sus fases de reloj. Ese circuito se **traduce a SystemVerilog síncrono y sintetizable**, para que pueda funcionar en tiempo real en una FPGA con el mismo comportamiento ciclo a ciclo que el chip original.

Se elige la **revisión B** porque es la que la comunidad ha reconstruido a partir del silicio. La Game Boy original tuvo varias revisiones de su chip (DMG-CPU, A, B, C y la versión encapsulada en resina), que no está garantizado que se comporten igual y que usan dos boot ROM distintas. PYNQBoy recrea exactamente un DMG-CPU B: si alguna prueba muestra un comportamiento propio de otra revisión, ese es el motivo.

Todo lo que tiene la Game Boy se recrea como lo hace la Game Boy; solo se añade a su alrededor lo que la Game Boy no tiene:

- **La consola:** un módulo DMG-CPU con **los mismos pines que el chip real** (bus externo, bus de vídeo, señales de la pantalla, líneas del joypad y sonido) y, a su alrededor, una **placa virtual** con la WRAM, la VRAM y un cartucho emulado, conectados a través de esos pines con su temporización original.
- **Lo que la Game Boy no tiene**, fuera de la consola: adaptadores que convierten las señales originales de la pantalla en **HDMI** y en una **pantalla LCD** conectada a la placa, la ruta del sonido hasta el **códec ADAU1761** y el **ARM en bare metal** del Zynq (sin sistema operativo) como controlador del sistema: carga el juego desde la microSD, inicializa los periféricos y ofrece depuración en la placa real.

> **Estado del proyecto: recién empezado.** De momento el repositorio contiene la documentación de referencia. El código se irá añadiendo paso a paso según se alcance cada hito.

## Por qué este proyecto

El mejor juguete que he tenido en mi vida me lo regalaron mis padres el día de Reyes (6 de enero) de 1991. No os podéis imaginar la ilusión que me hizo, las horas que jugué y el impacto que tuvo en mi desarrollo cultural. Nintendo entró a formar parte de mi vida como una gran influencia cultural y con unos valores que, bajo mi punto de vista, son los mejores de toda la industria del videojuego. Con los años he ido haciendo cosillas con las distintas consolas de bolsillo de Nintendo que he tenido.

Por otro lado, siempre me ha interesado el mundo de la emulación: ser capaz de programar un emulador de Z80, de Motorola 68000 y, cómo no, del Sharp LR35902. Pues bien, el momento ha llegado. Me hace muchísima ilusión embarcarme en este proyecto y espero que no sea el último en el ámbito de la emulación.

Mi objetivo es respetar al máximo el SoC y dotarlo de una capa externa que nos permita adentrarnos en el «retrofreakismo» de dotar a la Game Boy de algún elemento del momento dorado de la tecnología que estamos viviendo. Por supuesto, la IA va a jugar un papel importantísimo en este proyecto, pero no como redactora de código: esa parte quiero hacerla yo, y me hace mucha ilusión hacerla íntegramente. Si soy capaz de acabarlo, espero que lo disfrutéis con la misma intensidad con la que lo estoy haciendo yo.

— Javier Sanchis Muñoz

## Objetivo y novedad

Ya existen modelos del DMG-CPU a nivel de puertas obtenidos de su silicio, pero son **modelos de simulación** (GateBoy, dmg-sim, el modelo del SM83 de Gekkio, emu-russia/dmgcpu); ninguno funciona en una FPGA. Las Game Boy que sí funcionan en FPGA, incluida una en la PYNQ-Z2, son **diseños propios** que reproducen el comportamiento, no el circuito.

El objetivo de PYNQBoy es cubrir ese hueco: **el DMG-CPU completo, núcleo SM83 incluido, traducido desde los esquemas obtenidos por ingeniería inversa del silicio a lógica síncrona y funcionando en tiempo real en una FPGA.** A fecha de 19 de diciembre de 2026 no se ha encontrado ningún trabajo público anterior que lo haga. Solo se afirmará en este repositorio cuando el diseño funcione y su exactitud esté medida.

## Documentación

| Documento | Castellano | English |
|---|---|---|
| Infografía: la Game Boy DMG por dentro (bloques, siglas, buses, mapa de memoria, registros; 2 láminas) | [Infografia_GameBoy_DMG_ES.pdf](docs/Infografia_GameBoy_DMG_ES.pdf) | [GameBoy_DMG_Infographic_EN.pdf](docs/GameBoy_DMG_Infographic_EN.pdf) |

## Método

- **Traducción desde el silicio, bloque a bloque.** El autor escribe el RTL leyendo los esquemas, con los nombres de puerta originales (los códigos de cuatro letras de Furrtek) en los comentarios, para que cada línea se pueda trazar hasta el chip.
- **De lógica asíncrona a síncrona.** El chip original usa latches, varias fases de reloj, buses precargados y latches dinámicos. La versión para FPGA usa un único reloj rápido; cada fase original se convierte en una habilitación de reloj y cada latch en un biestable que captura en la fase correcta, sin cambiar el comportamiento ciclo a ciclo visto desde fuera.
- **Un modelo de referencia «dorado».** Cada bloque se cosimula con un modelo de simulación a nivel de puertas del chip original, comparando señales ciclo a ciclo, antes de pasar al siguiente bloque.
- **Las ROMs de test como segunda red de seguridad** (Blargg, mooneye-test-suite, `dmg-acid2`), con una tabla pública de resultados.
- **La placa, solo después de que la simulación cuadre.**

## Hoja de ruta

| N.º | Hito | Estado |
|---|---|---|
| 0 | Estudio del chip: partición en bloques, generación de reloj, fases y reset | Pendiente |
| 1 | Entorno de verificación: Verilator, cosimulación con el modelo de referencia y comparación de señales | Pendiente |
| 2 | Infraestructura de vídeo en la placa: salida HDMI y captura de las señales originales de la pantalla en un framebuffer | Pendiente |
| 3 | Generador de reloj y reset traducido a lógica síncrona | Pendiente |
| 4 | Temporizador y `DIV` | Pendiente |
| 5 | Interrupciones, decodificación de direcciones, HRAM e interfaz de la boot ROM | Pendiente |
| 6 | DMA de OAM | Pendiente |
| 7 | PPU y señales de la pantalla, mostradas por HDMI | Pendiente |
| 8 | Núcleo SM83 traducido desde sus esquemas | Pendiente |
| 9 | DMG-CPU completo con la placa virtual (WRAM, VRAM, cartucho emulado); ROMs de test | Pendiente |
| 10 | APU y sonido por el códec ADAU1761 | Pendiente |
| 11 | Joypad, pantalla LCD y cartuchos con MBC cargados desde la microSD | Pendiente |

## Estructura

```
docs/       Documentación de referencia en PDF (castellano e inglés)
```

Previsto a medida que crezca el proyecto: `rtl/` (SystemVerilog), `tb/` (testbenches), `sim/` (Verilator y cosimulación), `vivado/` (restricciones y block design), `sdk/` (código C del sistema de procesamiento) y `figures/`.

## Hardware y herramientas

- Placa TUL PYNQ-Z2, tarjeta microSD, monitor HDMI y una pantalla LCD (por elegir)
- Vivado 2018.2 y Xilinx SDK 2018.2
- Verilator para la simulación

**No se incluyen juegos comerciales ni la boot ROM de Nintendo.** Usa ROMs homebrew o de test libres, o copias de cartuchos que tengas.

## Trabajos relacionados

- **Modelos de simulación a nivel de puertas obtenidos del silicio:** [GateBoy](https://github.com/aappleby/metroboy), de Austin Appleby; [dmg-sim](https://github.com/msinger/dmg-sim), de msinger; el modelo del SM83 en [gb-research de Gekkio](https://github.com/Gekkio/gb-research/tree/main/sm83-cpu-core), y [emu-russia/dmgcpu](https://github.com/emu-russia/dmgcpu).
- **Game Boy en FPGA diseñadas a partir del comportamiento:** en la PYNQ-Z2, [gameboy-fpga](https://eli.lipsitz.net/posts/fpga-gameboy-emulator/), de Eli Lipsitz (Chisel, bajo Linux de PYNQ); en otras placas, el núcleo de Game Boy de MiSTer, [VerilogBoy](https://github.com/zephray/VerilogBoy), [FPGABoy](https://github.com/trun/fpgaboy) y el [IceBoy](https://iceboy.a-singer.de/) original de msinger, que su autor piensa reimplementar tras su investigación sobre los esquemas.
- **En la PYNQ-Z2 con síntesis de alto nivel:** [augustye/gameboy](https://github.com/augustye/gameboy), un emulador en C sintetizado con HLS y controlado desde un overlay de PYNQ.

## Material de terceros y créditos

Este proyecto se apoya en el trabajo de la comunidad de investigación de la Game Boy. Todo el material de terceros que se use se cita y se usa respetando su licencia.

| Material | Autor | Uso en este proyecto | Licencia |
|---|---|---|---|
| [DMG-CPU-Inside](https://github.com/furrtek/DMG-CPU-Inside): superposición sobre el silicio y esquemas del DMG-CPU B | Furrtek | Referencia para la traducción del chip | CC BY-SA 4.0 |
| [dmg-schematics](https://github.com/msinger/dmg-schematics): esquemas corregidos del DMG-CPU B y del núcleo SM83, y netlists | msinger y colaboradores | Referencia principal para la traducción, SM83 incluido | Derivado del trabajo de Furrtek (CC BY-SA 4.0); ver el repositorio |
| [dmg-sim](https://github.com/msinger/dmg-sim): modelo de simulación a nivel de puertas | msinger | Modelo de referencia «dorado» en los testbenches; no se copia en el RTL | CC BY-SA 4.0 |
| [Pan Docs](https://gbdev.io/pandocs) y *Game Boy: Complete Technical Reference* | Comunidad gbdev; Gekkio | Referencia técnica para la documentación | Ver cada fuente |
| ROMs de test (Blargg, mooneye-test-suite, `dmg-acid2`) | Sus autores | Verificación; no se redistribuyen | Ver cada fuente |

## Contexto

Proyecto personal desarrollado mientras curso el Máster Multinacional en Microelectrónica de la Universitat de València. No forma parte de ningún trabajo de asignatura. La PYNQ-Z2 es la placa que se usa en la asignatura de Sistemas Embebidos del máster. Los objetivos son entender un chip real hasta sus puertas lógicas, aprender a traducir lógica asíncrona antigua a lógica síncrona para FPGA y practicar paso a paso el codiseño hardware/software.

## Autoría y origen del material

La traducción a RTL, el código, el entorno de verificación y las decisiones son obra del autor. La traducción se basa en los esquemas de terceros citados arriba; no se copia en el RTL código de otros núcleos ni de modelos de simulación. La documentación describe el hardware de la Game Boy con redacción y maquetación propias.

## Uso de inteligencia artificial

En este proyecto se usa un asistente de IA (Claude, de Anthropic) **como consultor y para la documentación**, no para escribir el código:

- **Consulta:** explicar la arquitectura de la Game Boy y los esquemas obtenidos por ingeniería inversa, proponer el método, la hoja de ruta y las decisiones de diseño, investigar los trabajos relacionados y sus licencias, y revisar los diseños y el código del autor cuando este lo pide.
- **Documentación:** preparar la infografía y los documentos de referencia, redactar los README y preparar y subir el material a GitHub.
- **Código:** el código SystemVerilog y C lo escribe el autor, paso a paso. La IA puede revisarlo y sugerir correcciones, pero no lo escribe.

**Por qué uso IA.** Trabajar con un asistente de IA me permite llegar a sitios a los que no llegaría solo, o al menos no en tan poco tiempo. Lo veo como un exoesqueleto para el cerebro: la diferencia entre labrar con azada o con tractor. El tractor no decide qué sembrar ni dónde; esas decisiones, la ejecución del trabajo en las herramientas reales y la responsabilidad del resultado siguen siendo mías. Por eso indico siempre qué partes de mi trabajo se han hecho con ayuda de IA: no pretendo adueñarme del trabajo de la IA ni hacerlo pasar por mío.

## Licencia

- **Código original** (escrito desde cero, no derivado de los esquemas: adaptadores de vídeo, entorno de verificación, scripts y software en C): [Apache 2.0](LICENSE). Conserva el fichero [NOTICE](NOTICE) en cualquier redistribución.
- **RTL traducido desde los esquemas del DMG-CPU:** se distribuirá en condiciones compatibles con la licencia CC BY-SA 4.0 de esos esquemas (CompartirIgual), citando a sus autores. La licencia exacta se fijará antes de añadir el primer fichero de este tipo.
- **Documentación y figuras** (`docs/`, `figures/`): [CC BY 4.0](LICENSE-docs). Las figuras derivadas de los esquemas de terceros, si las hay, llevarán CC BY-SA 4.0 y el crédito correspondiente.

Game Boy y Nintendo son marcas de Nintendo Co., Ltd. Este es un proyecto independiente, sin relación con Nintendo, AMD/Xilinx ni TUL, que no lo patrocinan ni lo respaldan. Con este proyecto no se distribuye la boot ROM de Nintendo, ni ROMs de juegos, ni otros datos de juegos protegidos por derechos de autor. Todo se proporciona «tal cual», sin garantía de ningún tipo.

## Cómo citar

> Sanchis Muñoz, J. (2026). *PYNQBoy: el chip de la Game Boy original, traducido de su silicio a la PYNQ-Z2.* https://github.com/ikn00s/PYNQBoy

Ver también [CITATION.cff](CITATION.cff).

## Autor

**Javier Sanchis Muñoz** · javio@javio.org · [github.com/ikn00s](https://github.com/ikn00s)
