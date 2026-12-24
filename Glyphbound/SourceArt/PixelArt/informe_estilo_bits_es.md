# Informe: estilo "de bits" de los sprites del escritorio

## Veredicto

**Estilo 16 bits (era SNES / Mega Drive), en un tamaño grande que ya se acerca a la estética "hi-bit" / 32 bits (PS1, Saturn, Metal Slug).**

No es 8 bits: la cantidad de colores, el sombreado por rampas y la resolución están muy por encima de lo que permitía una NES.

## Datos medidos

| Archivo | Lienzo | Sprite real (bbox) | Colores únicos | Paleta |
|---|---|---|---|---|
| baston1 | 100×100 | 22×90 | 9 | DawnBringer 32 |
| baston2 | 100×100 | 22×90 | 9 | (sin paleta guardada) |
| baston3 | 100×100 | 22×90 | 10 | (sin paleta guardada) |
| baston1.2 | 100×100 | 30×91 | 12 | (sin paleta guardada) |
| spada | 100×100 | 27×89 | 11 | DawnBringer 32 |
| axe | 100×100 | 62×99 | 11 | DawnBringer 32 |
| sscudo | 100×100 | 78×73 | 12 | DawnBringer 32 |
| sscudo adnto | 100×100 | 78×73 | 16 (4 capas) | DawnBringer 32 |
| valki | 100×100 | 75×93 | 18 | DawnBringer 32 |

Ningún archivo usa semitransparencias: todos los píxeles son 100 % opacos o 100 % transparentes.

## Por qué 16 bits

- **Colores por sprite:** la SNES usaba paletas de 16 entradas por sprite (15 colores más el transparente). Casi todos tus sprites caen ahí, con entre 9 y 16 colores. La NES (8 bits) solo permitía 3 colores más el transparente por sprite.
- **Sombreado:** usas rampas de 3 a 5 tonos por material (metal, madera, pelo, armadura), contorno oscuro y brillos puntuales. Es el lenguaje visual típico de 16 bits.
- **Paleta DawnBringer 32:** es una paleta moderna muy asociada al estilo retro de 16 bits.

## Lo que lo empuja hacia hi-bit / 32 bits

- **Tamaño:** los sprites miden unos 90 a 99 px de alto. Un personaje típico de SNES medía entre 32 y 64 px. A 90 px o más ya estás en la escala de Castlevania: Symphony of the Night, Metal Slug o los juegos indie "hi-bit" (Owlboy, Blasphemous).
- **Valki** tiene 18 colores, un poco más del límite estricto de 16 bits.
- **Las curvas largas y suaves** (la hoja del hacha, las alas) se benefician de esa resolución alta.

## Recomendaciones según el objetivo

- **Para un 16 bits "auténtico":** limita cada sprite a 15 colores y considera bajar los personajes a unos 48–64 px de alto. Las armas, como ítems, quedarían en 16–32 px.
- **Para hi-bit moderno:** lo que tienes ya funciona. Mantén la coherencia: el mismo lienzo de 100×100, la misma paleta (asigna DB32 también a baston1.2, baston2 y baston3) y la misma densidad de píxel en todos los assets.
