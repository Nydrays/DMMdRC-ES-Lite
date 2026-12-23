# ⚠️ ESTO ES UN PARCHE, NO CONTIENE EL VIDEOJUEGO

> **DRAMAtical Murder re:connect — Parche de español (Lite, solo texto)**
>
> Este repositorio contiene **solo el parche de traducción al español**. No incluye el juego, ni su ejecutable, ni sus imágenes, ni su audio. Para usarlo necesitas una copia legal de **DRAMAtical Murder re:connect** para PC.

## ✅ No hace falta cambiar la región de Windows

**No necesitas cambiar el idioma ni la región del equipo**, ni instalar el idioma japonés, ni usar Locale Emulator, ni instalar fuentes. El parche incluye un `version.dll` que hace que el juego use la codificación japonesa (CP932) **solo dentro del juego** y carga su propia fuente de forma privada. Funciona en Windows en español (y en otros idiomas) sin tocar la configuración del sistema.

## Descargar

En **[Releases](https://github.com/Nydrays/DMMdRC-ES-Lite/releases/latest)** hay dos archivos:

- **`DMMdRC-ES-Lite-v1.0.exe`** — Instalador (recomendado). Busca el juego, lo pone en español y crea un acceso directo. Si tu juego no tiene las imágenes en inglés, te pregunta si quieres descargarlas e instalarlas (extra opcional, 43 MB).
- **`DMMdRC-ES-Lite-v1.0-portable.zip`** — Portable (sin instalador). Descomprime todo su contenido dentro de la carpeta del juego (donde está `DMMdrc.exe`) y abre el juego.

## 🧭 ¿No sabes usar GitHub? Guía rápida con imágenes

**Paso 1.** En esta página, haz clic en **Releases** (columna de la derecha) → **DMMdRC-ES-Lite v1.0**.

[![Paso 1](guia/1-releases.png)](guia/1-releases.png)

**Paso 2.** Baja hasta **Assets** y haz clic en **DMMdRC-ES-Lite-v1.0.exe** (instalador, recomendado). La opción **portable.zip** es solo si prefieres copiar los archivos a mano dentro de la carpeta del juego.

[![Paso 2](guia/2-descargar.png)](guia/2-descargar.png)

**Paso 3.** Abre el archivo descargado y pulsa **INSTALAR PARCHE**. Si Windows avisa de que el programa no tiene firma: **Más información → Ejecutar de todas formas**. Si no encuentra el juego, pulsa **Cambiar...** y elige la carpeta donde está instalado.

[![Paso 3](guia/3-instalar.png)](guia/3-instalar.png)

**Paso 4.** Si aparece la pregunta de las imágenes en inglés, pulsa **Sí** para tener también los menús y dibujos en inglés (43 MB), o **No** para dejarlos como estén.

[![Paso 4](guia/4-imagenes-en-ingles.png)](guia/4-imagenes-en-ingles.png)

Para desinstalar: abre el instalador otra vez y pulsa **Desinstalar**. Si usas el portable, borra `nss-patch.npa`, `DMMdRCES.ttf` y `version.dll` de la carpeta del juego.

## Imágenes en inglés (opcional)

Esta versión **solo traduce el texto**. Menús, botones, tarjetas, tuits, galería, glosario, perfiles y diálogos de confirmación son imágenes y quedan como estén en tu juego (en inglés si tienes el parche inglés; en japonés si no).

Si usas el **instalador**, puede descargar por ti `cg-patch.npa` (43 MB) del parche inglés desde Internet Archive y comprobarlo. También puedes hacerlo a mano:

1. Descarga `DMMd reconnect - Fullset.zip` desde https://archive.org/details/dmmd-reconnect-fullset
2. Copia `Patches/cg-patch.npa` a la carpeta del juego.

## Créditos y licencias

- **Juego:** DRAMAtical Murder re:connect — Nitro+CHiRAL / Nitroplus.
- **Parche inglés (texto e imágenes):** equipo de Aarinfantasy: iz, good haro, chikan, annette, sunny, rhys, ren, yum, myth, rocbase y Swiftnissity.
- **Traducción española:** nydrays.
- **Fuente:** `DMMdRCES.ttf`, derivada de Migu 1M (M+ FONTS PROJECT / IPA). Licencias en [`LICENCIAS.txt`](LICENCIAS.txt) e [`IPA_Font_License_Agreement_v1.0.txt`](IPA_Font_License_Agreement_v1.0.txt).

## 🛠️ Para otros traductores: cómo hacer un parche para este juego

*¿Quieres traducir DRAMAtical Murder re:connect a tu idioma sin pedir a la gente que cambie la región de Windows y consiguiendo que se vean los caracteres especiales de tu idioma? Este es el método que usamos. (English version below.)*

### El problema

- El juego es japonés y espera la codificación **Shift-JIS (CP932)**. En un Windows no japonés, sin cambiar la configuración regional, el motor no arranca bien.
- Los textos de los scripts están en CP932. Las letras con tilde o caracteres que no existen en Shift-JIS no se pueden escribir directamente.
- Los scripts van en paquetes `.npa`: `nss.npa` (texto) y `cg.npa` (imágenes). Si existen, el juego carga antes sus parches **`nss-patch.npa`** y **`cg-patch.npa`**.

### La solución que usamos

1. **Un `version.dll` de compatibilidad (proxy de 32 bits)** copiado junto al ejecutable del juego:
   - Exporta las mismas funciones que el `version.dll` de Windows, por lo que el juego lo carga sin modificar su `.exe`.
   - Dentro del proceso del juego fuerza la página de códigos 932: hace que `GetACP`/`GetOEMCP` devuelvan 932 y engancha `MultiByteToWideChar`, `WideCharToMultiByte`, `GetCPInfo`, `GetCPInfoExA/W` e `IsDBCSLeadByteEx` para cambiar la página 0 (ANSI) o 1252 por 932. Así el motor arranca y decodifica Shift-JIS aunque Windows esté en español u otro idioma.
   - Se salta los procesos auxiliares (`SdActi.exe`, desinstaladores, instaladores…) por nombre de ejecutable, para no tocarlos.
   - Carga la fuente personalizada solo dentro del juego con `AddFontResourceExA("DMMdRCES.ttf", FR_PRIVATE, 0)`: no se instala en Windows ni se toca el registro.
2. **Una fuente propia con los caracteres especiales** (`DMMdRCES.ttf`):
   - Se parte de una fuente libre con licencia compatible (aquí **Migu 1M**, de M+ FONTS / IPA; nada de copiar MS Gothic).
   - Se mantienen las métricas de MS Gothic: ASCII y media anchura = 0,5 em; kana/kanji/anchura completa = 1 em. Así el texto ocupa exactamente lo mismo y no se desbordan las cajas.
   - Se eligen códigos Shift-JIS de **media anchura** (por ejemplo los kana de media anchura, rango 0xA1–0xDF) y se ponen ahí los glifos de los caracteres especiales del idioma (en español: `á é í ó ú ü ñ ¿ ¡ « »` y sus mayúsculas). Después se renombra la fuente.
   - En los scripts se cambia `SetFont("...")` por `SetFont("DMMdRCES", ...)` para que ese texto se dibuje con la fuente nueva.
3. **Traducir solo las líneas de texto de los scripts**:
   - Se extraen los `.npa` con herramientas libres como [GARbro](https://github.com/morkt/GARbro) (MIT) o [npa-python](https://github.com/fffonion/npa-python).
   - Se traduce **solo el texto plano dentro de bloques `<PRE>...</PRE>`**. No se tocan etiquetas, comandos, variables, comentarios, identificadores, rutas ni nombres de recursos.
   - Cada carácter especial se escribe como el byte del código de media anchura elegido; el ASCII se queda igual.
   - Los cuadros `Message(...)` del sistema son ventanas normales de Windows y usan la fuente del sistema: ahí no sirve este truco. Conviene escribirlos sin caracteres especiales o adaptarlos aparte.
   - Se empaquetan los scripts modificados en `nss-patch.npa` (mismo formato NPA; para parches suele ser zlib sin cifrar) y se deja en la carpeta del juego. Para las imágenes con texto se editan los PNG/JPG y se empaquetan igual en `cg-patch.npa`.
4. **Distribuir solo archivos propios**: `version.dll`, la fuente, `nss-patch.npa` (y `cg-patch.npa` si traduces imágenes). **No** redistribuyas el ejecutable del juego, ni `nss.npa`/`cg.npa` originales, ni fuentes de Microsoft (MS Gothic).

### Para otro idioma

La misma técnica sirve para idiomas con alfabeto latino y letras extra (francés, alemán, italiano, portugués, polaco, etc.): solo hay que elegir los caracteres especiales, mapearlos a códigos de media anchura libres y generar la fuente. Para escrituras que necesitan muchos glifos (chino, coreano, cirílico…) el detalle puede cambiar (anchuras, fuentes completas, edición de imágenes), pero la idea de fondo es la misma: **DLL que fuerza CP932 dentro del proceso + fuente propia + parche con solo los archivos traducidos**.

---

### How to make a patch for this game (English)

*Want to translate DRAMAtical Murder re:connect into another language without asking players to change their Windows locale, while still showing your language's special characters? This is the approach we used.*

**The problem**

- The game is Japanese and expects **Shift-JIS (CP932)**. On non-Japanese Windows, without changing the system locale, the engine does not start properly.
- Script text is CP932. Accented letters or characters outside Shift-JIS cannot be typed directly.
- Scripts live in `.npa` archives: `nss.npa` (text) and `cg.npa` (images). If present, the game loads the **`nss-patch.npa`** and **`cg-patch.npa`** overlays first.

**Our solution**

1. **A compatibility `version.dll` (32-bit proxy)** placed next to the game executable:
   - It exports the same functions as Windows' `version.dll`, so the game loads it without modifying the `.exe`.
   - Inside the game process it forces code page 932: `GetACP`/`GetOEMCP` are patched to return 932, and `MultiByteToWideChar`, `WideCharToMultiByte`, `GetCPInfo`, `GetCPInfoExA/W` and `IsDBCSLeadByteEx` are hooked to map code page 0 (ANSI) or 1252 to 932. The engine starts and decodes Shift-JIS even on Spanish or other non-Japanese Windows.
   - Helper executables (`SdActi.exe`, uninstallers, installers...) are skipped by file name so they are not affected.
   - It loads the custom font privately inside the game only: `AddFontResourceExA("DMMdRCES.ttf", FR_PRIVATE, 0)`. Nothing is installed system-wide and the registry is untouched.
2. **A custom font with the special characters** (`DMMdRCES.ttf`):
   - Start from a free font with a compatible license (here **Migu 1M**, from M+ FONTS / IPA; do not copy MS Gothic).
   - Keep MS Gothic metrics: ASCII and halfwidth = 0.5 em; kana/kanji/fullwidth = 1 em. Text then takes exactly the same space and boxes do not overflow.
   - Pick spare **single-byte halfwidth** Shift-JIS codes (e.g. the halfwidth kana range, 0xA1–0xDF) and put the language's special glyphs there (Spanish: `á é í ó ú ü ñ ¿ ¡ « »` and their uppercase forms), then rename the font.
   - Change the scripts' `SetFont("...")` calls to `SetFont("DMMdRCES", ...)` so that text is drawn with the new font.
3. **Translate only the plain text lines of the scripts**:
   - Extract the `.npa` archives with free tools such as [GARbro](https://github.com/morkt/GARbro) (MIT) or [npa-python](https://github.com/fffonion/npa-python).
   - Translate **only plain text lines inside `<PRE>...</PRE>` blocks**. Never touch tags, commands, variables, comments, identifiers, paths or resource names.
   - Write each special character as the chosen halfwidth slot byte; ASCII stays as ASCII.
   - System `Message(...)` boxes are native Windows dialogs using the system font: the font trick does not apply there. Keep them ASCII or handle them separately.
   - Repack modified scripts as `nss-patch.npa` (same NPA format; patches are usually zlib-compressed and unencrypted) and place it in the game folder. For images with baked-in text, edit the PNG/JPG files and repack them the same way as `cg-patch.npa`.
4. **Ship only your own files**: `version.dll`, the font, `nss-patch.npa` (and `cg-patch.npa` if you translate images). Do **not** redistribute the game executable, the original `nss.npa`/`cg.npa`, or Microsoft fonts (MS Gothic).

**Other languages**

The same technique works for Latin-script languages with extra letters (French, German, Italian, Portuguese, Polish...): choose your special characters, map them to free halfwidth codes and build the font. For scripts that need many glyphs (Chinese, Korean, Cyrillic...), the details may differ (widths, full fonts, image editing), but the core idea is the same: **process-local CP932 DLL + custom font + a patch containing only translated files**.

## Apoyar el parche

Es gratis. Si te ha gustado y quieres apoyar el trabajo: **[ko-fi.com/nydrays](https://ko-fi.com/nydrays)** 💙

## Aviso legal

Parche no oficial, gratuito y sin ánimo de lucro. No incluye el juego: necesitas una copia legal de DRAMAtical Murder re:connect. No está afiliado a Nitroplus, Nitro+CHiRAL ni JAST USA. Contenido para mayores de 18 años. Este repositorio no contiene archivos del juego. Si eres titular de derechos y quieres retirar algo, abre un issue.
