# Ed, Edd n Eddy: The Mis-Edventures en castellano (PlayStation 2)

Parche gratuito que traduce al español de España la versión europea de *Ed, Edd n Eddy: The Mis-Edventures*. Traduce textos, menús y carteles, y activa subtítulos en los vídeos y las escenas de la historia.

> **Traducción hecha con inteligencia artificial.** La IA (Claude, de Anthropic) analizó los archivos, transcribió y tradujo los diálogos, rehízo los carteles, creó el parche e hizo pruebas en PCSX2. **EmeZer0** puso la idea y las reglas de la traducción, la probó en PS2 y en PCSX2 durante varios timos y ha revisado alrededor del 30 % del texto. El resto no lo ha revisado una persona.

## Descarga

**[Descargar la última versión](../../releases/latest)**

El ZIP contiene solo las diferencias. No incluye el juego.

También puedes verlo en su [ficha de Ya Traducido](https://yatraducido.es/juego/ed-edd-n-eddy-the-mis-edventures/).

## Qué está traducido

| Parte | Estado |
|---|---|
| Textos del juego | Traducidos (527 de 527) |
| Menús | Traducidos |
| Subtítulos de la historia | 249 de los 252 que se muestran |
| Vídeos de la historia | Voz en inglés con subtítulos en castellano |
| Vídeos extra ocultos | En inglés, sin subtítulos |
| Imágenes con texto (carteles y pantallas de carga) | Traducidas (48 de 48); el logotipo se conserva |
| Voces | En inglés |
| Frases sueltas durante la partida | En inglés, sin subtítulos |

El juego original no muestra subtítulos: los tenía preparados, pero vacíos y desactivados.

## Capturas

![Menú principal con Nueva partida, Cargar partida y Créditos](Capturas/01-menu.png)
*Menú principal.*

![Los tres Eds en el primer vídeo, con un subtítulo en castellano](Capturas/02-video-subtitulado.png)
*Primer vídeo de la historia, con subtítulos.*

![Menú de ajustes en castellano](Capturas/03-ajustes.png)
*Menú de ajustes.*

![Cuadro de texto: Consigue cubitos de hielo para hacer granizados](Capturas/04-objetivo.png)
*Objetivo del primer timo.*

![Pantalla de carga con el rótulo Pesadilla en Ed Street](Capturas/05-cartel.png)
*Pantalla de carga del quinto timo, mientras se colorea.*

![Eddy y Doble D hablando, con subtítulos](Capturas/06-escena-dialogo.png)
*Escena subtitulada del quinto timo.*

![Las hermanas Kanker con el Señor Ñam Ñam](Capturas/07-escena-kanker.png)
*Las Kanker, en la misma escena.*

## Requisitos

- Tu propia copia del juego en formato ISO.
- **Región:** Europa (PAL). **Código:** SLES-53747.
- Windows 10 u 11.
- 1,8 GB libres en el disco donde esté la ISO.

La ISO debe ser exactamente esta:

| Dato | Valor |
|---|---|
| Tamaño | 1.786.511.360 bytes |
| CRC32 | `611989D4` |
| SHA-1 | `F9D8A4E02ABDBE46B3702A05223839DFF4FB0A6E` |

El parcheador lo comprueba solo. Si quieres mirarlo tú, abre PowerShell y escribe esto con la ruta de tu ISO:

```powershell
Get-FileHash -Algorithm SHA1 "C:\Juegos\mi-juego.iso"
```

No sirve para la versión americana ni para GameCube, Xbox, PC o Game Boy Advance.

## Instalación

1. Descarga el ZIP desde [la última versión](../../releases/latest).
2. Haz clic derecho sobre él, elige **Extraer todo** y abre la carpeta que se crea.
3. Arrastra tu ISO encima de **Parchear.bat**. También puedes hacer doble clic en él y elegir la ISO.
4. Espera a que aparezca **Correcto**. Suele tardar alrededor de un minuto, según tu disco.
5. Junto a tu ISO aparecerá otra que termina en **(ES)**. Esa es la traducida.
6. Ábrela en PCSX2 o cópiala a la carpeta `DVD` de OPL.

Tu ISO original no se modifica.

## Volver al original

Borra la ISO que termina en **(ES)** y usa la tuya de siempre. El parche no instala nada en el ordenador.

## Problemas frecuentes

| Qué pasa | Qué hacer |
|---|---|
| «El CRC32 del original no coincide» o «tamaño distinto» | Tu ISO es de otra versión o está modificada. Compárala con la tabla de requisitos. |
| «Ya existe» | Ya hay una ISO terminada en (ES) en esa carpeta. Muévela o bórrala y repite. |
| Windows avisa de que el archivo viene de internet | Es normal en los `.bat` descargados. Puedes abrir `Parchear.bat` y `Parchear.ps1` con el Bloc de notas para ver lo que hacen. |
| No encuentra el parche | Descomprime el ZIP entero, sin sacar solo el `.bat`. |
| OPL no muestra el juego | Comprueba que está en la carpeta `DVD` y prueba con un nombre más corto, como `SLES_537.47.Ed Edd n Eddy.iso`. |
| No usas Windows | Aplica el archivo `.bps` con un programa compatible con parches BPS. |

## Fallos conocidos

- Las frases sueltas que dicen los personajes mientras juegas (547 audios) siguen en inglés y sin subtítulos.
- Los vídeos extra ocultos y los avisos legales grabados en vídeo siguen en inglés.
- Puede faltar un subtítulo en tres momentos: el vídeo final y una escena del timo 2, y el vídeo final del timo 6. Ahí no se reconocieron palabras.
- Los diálogos se transcribieron de oído con reconocimiento de voz, porque el disco no trae guion. Hay siete frases con el original dudoso.
- No se encontró una fuente fiable del doblaje de España. «Rompemuelas», «Grandullón» o «Cabeza Calcetín» son decisiones de este proyecto.
- **Nadie ha completado todavía el juego con el parche.** En todo lo probado funciona bien y no se conoce ningún fallo que impida avanzar.

## Comprobar la descarga

SHA-256 de `Ed_Edd_n_Eddy_PS2_Castellano_v1.0.zip`:

```
a97db08ee3ba2cd29a515337d461c8ef3564fba86cfcf82827b8ad9c10c20688
```

En PowerShell, dentro de la carpeta donde lo hayas descargado:

```powershell
Get-FileHash -Algorithm SHA256 "Ed_Edd_n_Eddy_PS2_Castellano_v1.0.zip"
```

Da igual que salga en mayúsculas o en minúsculas.

## Avisar de un fallo

[Abre un issue](../../issues/new) con:

- Una captura o una foto de la pantalla.
- El timo y el momento en que pasa.
- Si juegas en PS2 o en PCSX2.

## Créditos

- **Idea, reglas, pruebas y revisión parcial:** EmeZer0.
- **Análisis, traducción, imágenes, parche y pruebas en emulador:** Claude (Anthropic).
- **Herramientas:** Python, NumPy, Pillow, FFmpeg, Whisper mediante pywhispercpp, y PCSX2. El parche usa el formato BPS.
- **Juego original:** Artificial Mind & Movement y Midway. *Ed, Edd n Eddy* es una creación de Danny Antonucci para Cartoon Network.

## Aviso

Proyecto de aficionados, gratuito y sin relación con los dueños del juego ni de la serie. No incluye el juego: necesitas tu propia copia. Las marcas y las imágenes del juego pertenecen a sus dueños.

Más traducciones en [yatraducido.es](https://yatraducido.es).
