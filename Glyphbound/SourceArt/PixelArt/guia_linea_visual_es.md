# Guía de línea visual: pixel art de fantasía oscura

Documento base para definir y mantener coherente el arte del proyecto. Se construyó a partir del análisis de los 9 sprites actuales: `valki`, `axe`, `spada`, `sscudo`, `sscudo adnto`, `baston1`, `baston1.2`, `baston2` y `baston3`.

---

## 1. Cómo definir el arte (una frase)

> **Pixel art hi-bit de fantasía oscura, inspirado en la estética de 16 bits.**

En inglés, para un pitch o una tienda: *"Dark fantasy hi-bit pixel art, 16-bit inspired"*.

Qué significa cada parte:

- **Hi-bit:** pixel art moderno que conserva el lenguaje retro (píxel duro, contorno, paleta reducida por sprite) pero sin las limitaciones de una consola. Permite sprites grandes, más colores y detalle fino.
- **Inspirado en 16 bits:** toma la tradición de SNES y Mega Drive: sombreado por rampas, contorno oscuro y brillos puntuales.
- **Fantasía oscura:** fondos de material oscuro (hierro, obsidiana) con acentos de color saturado (sangre, fuego, arcano, hielo).

Referencias de tono: *Castlevania: Symphony of the Night*, *Blasphemous*, *Eitr*, *Children of Morta*.

---

## 2. Pilares visuales

1. **Silueta primero.** Cada objeto debe reconocerse solo por su forma negra: hacha creciente, espada recta, escudo redondo, bastón con cabeza ornamentada.
2. **Material oscuro + acento brillante.** La mayor parte del sprite va en tonos apagados. El color saturado se reserva para lo mágico o lo importante: gemas, orbes, filos, cabello.
3. **Píxel limpio.** Sin semitransparencias ni antialias automático. Todos los sprites actuales ya cumplen esto (alpha 0 o 255).
4. **Pocas rampas, bien elegidas.** Cada material tiene una rampa fija y no se inventan tonos nuevos sprite por sprite.

---

## 3. Formato y escala

| Regla | Valor |
|---|---|
| Lienzo de asset (armas, escudos, personajes) | 100×100 px |
| Dimensión mayor del sprite | 88–96 px |
| Margen mínimo con el borde del lienzo | 2 px |
| Resolución | 1:1, sin escalar dentro del lienzo |
| Transparencia | Solo 0 % o 100 % |
| Fotogramas de animación | 6 fps como base (el valor que ya usan los archivos) |

**Pendiente de decidir:** hoy el personaje (`valki`, 93 px) y las armas (89–99 px) tienen casi la misma altura. Eso funciona para íconos de inventario o fichas de equipo, pero no para armas empuñadas en el juego. Define dos escalas por separado:

- **Escala de ícono:** la actual, con el objeto ocupando todo el lienzo.
- **Escala en mundo:** el arma proporcional a la mano del personaje. Por ejemplo, una espada de unos 40–50 px para un personaje de 93 px.

`axe` mide 99 px de alto y toca el borde del lienzo. Conviene reducirlo o recentrarlo para respetar el margen.

---

## 4. Contorno

- **Contorno exterior:** `#000000`, de 1 px y en todo el perímetro. Ya es el color de contorno de `valki`, `axe`, `spada` y los escudos.
- **Contorno interior** (separación entre piezas, como hoja y guarda o correa y metal): usa el tono más oscuro de la rampa del material, no negro.
- **Bastones:** hoy usan `#1D1D25` como tono más oscuro y no tienen contorno negro. Elige una de dos opciones y aplícala a los cuatro:
  - Añadir un contorno `#000000` por fuera, para unificar con el resto (recomendado).
  - Mantenerlos sin negro y documentarlo como excepción de la familia "obsidiana".
- **Grosor:** 1 px siempre. Evita esquinas dobles (contorno de 2 px en las diagonales) salvo que se busque peso a propósito.

---

## 5. Luz y sombreado

- **Fuente de luz:** arriba a la izquierda. Los brillos del escudo y de la hoja de la espada ya siguen esa lógica, así que debe aplicarse a todo.
- **Rampa por material:** entre 3 y 5 tonos (sombra profunda, sombra, base, luz y brillo especular).
- **Brillo especular:** de 1 a 3 píxeles casi blancos, solo en metal pulido, gemas y orbes. No se pone brillo especular en madera, tela ni piedra.
- **Rampas con desplazamiento de tono** (*hue shifting*): las sombras tiran a frío (azul o violeta) y las luces a cálido (amarillo). Esto aporta vida en fantasía oscura y evita los grises "sucios".
- **Texturas:** el ruido de píxeles sueltos en el escudo funciona como desgaste. Úsalo solo en materiales rugosos (hierro viejo, piedra, madera), nunca en metal pulido ni en piel.
- **Dithering:** opcional y solo en superficies grandes y planas. Evítalo en sprites pequeños o animados.

---

## 6. Paleta maestra

Hoy los 9 sprites suman **81 colores únicos**, y la paleta cargada (*DawnBringer 32 copy*) casi no se usa. Además hay duplicados que el ojo no distingue (`#000000`/`#010101`, `#434848`/`#434846`, y seis blancos distintos). La propuesta es consolidar en rampas fijas, partiendo de los colores que ya usas.

### Neutros y contorno
| Uso | Colores |
|---|---|
| Contorno | `#000000` |
| Blanco especular (único) | `#F0F0F0` |

### Hierro / acero (escudo, hacha, espada)
`#262827` → `#373837` → `#434848` → `#555957` → `#758685` → `#9DAAA9` → `#B8C3BD` → `#E5DCDC`

- Hierro viejo y oscuro (escudo, hacha): los primeros 5 tonos y `#B8C3BD` como brillo.
- Acero pulido (espada): de `#758685` a `#E5DCDC`.
- La hoja del hacha usa grises cálidos (`#2F2A2A`, `#544F49`, `#B7B3AF`). Pásala a esta rampa o crea una rampa "hierro cálido" y documéntala.

### Obsidiana (vara de los bastones mágicos)
`#1D1D25` → `#252734` → `#32343C` → `#655478` (luz)

### Madera
`#41290D` → `#57220D` → `#6C4B24` → `#8D2B11` → `#926806`

Hoy la madera del hacha (marrón neutro) y la de `baston1` (marrón rojizo) son distintas. Elige una dirección y úsala en ambas.

### Hueso / marfil (guarda de la espada, alas)
`#85836A` → `#A19D4F` → `#E2DE9C` → `#E6E4B3` → `#F5F3CF`

### Piel
`#F9C990` → `#FBD6AA` → `#EFD9BF`

Falta un tono de sombra de piel. Añade uno cálido y algo rosado, en la línea de `#C88A6A`.

### Acentos elementales (lo único saturado)
| Elemento | Rampa | Dónde se usa |
|---|---|---|
| Sangre / rojo | `#4B0A0A` → `#810505` → `#B70000` → `#FF0000` | canal de la espada, gema del hacha, cabello de Valki |
| Fuego | `#4B0F0F` → `#BC2A12` → `#F03416` → `#F3610B` | `baston3` |
| Arcano / vacío | `#441974` → `#650075` → `#8548C0` → `#B83ECC` → `#C0A2E1` | `baston1.2`, gemas del escudo |
| Hielo | `#1C8B9B` → `#14AFB4` → `#00F6FF` | `baston2` |
| Armadura de Valki | `#00168A` → `#384692` → `#717694` | Valki |

En total son unos **50 colores**, frente a los 81 actuales, y todos con un rol claro. Guárdalos como paleta propia del proyecto en Pixelorama y deja de usar DawnBringer 32 como paleta de referencia, porque no es la que realmente estás usando.

### Presupuesto de color por sprite
- Armas y objetos: hasta 16 colores.
- Personajes: hasta 24 colores.
- Máximo 1 o 2 rampas de acento por sprite.

---

## 7. Lenguaje de diseño por familia

### Bastones (sistema de variantes)
Ya existe un sistema muy bueno. Conviene formalizarlo:

| Variante | Vara | Cabeza | Lectura |
|---|---|---|---|
| `baston1` | madera rojiza | orbe plateado | básico / mundano |
| `baston1.2` | obsidiana | orbe arcano + partículas flotantes | vacío / sombra |
| `baston2` | obsidiana | orbe de hielo | hielo |
| `baston3` | obsidiana + vetas de lava | orbe de fuego | fuego |

**Regla:** la silueta base (22×90 px) se mantiene y solo cambia la rampa de acento. Las partículas sueltas de `baston1.2` y las vetas de `baston3` son un buen marcador de "nivel mágico". Úsalos de forma consistente: la variante básica no lleva efectos, la elemental lleva vetas o partículas.

### Armas de metal
Hierro oscuro, contorno negro y un solo acento de rojo (gema o canal). La espada y el hacha ya siguen este patrón.

### Escudos
Base redonda de hierro con desgaste texturizado y cruz en relieve. La versión adornada añade gemas arcanas y una correa de madera. Las variantes futuras deben cambiar los adornos, no la base.

### Personajes
Valki marca la referencia: armadura de color sólido saturado, cabello como acento principal y elementos secundarios (alas) en tonos marfil apagados para no competir con el cuerpo.

---

## 8. Lo que no se hace

- Usar colores fuera de la paleta maestra.
- Antialias automático, semitransparencias, desenfoque o degradados suaves.
- Usar blanco puro `#FFFFFF` y otros blancos sueltos. Solo existe `#F0F0F0`.
- Acentos saturados en superficies grandes (el acento es pequeño y puntual).
- Mezclar contornos negros y no negros dentro de la misma familia.
- Luz que venga de direcciones distintas en sprites que aparecen juntos.
- Ruido de textura en metal pulido o en piel.

---

## 9. Inconsistencias actuales y acciones

| Problema | Archivos | Acción |
|---|---|---|
| 81 colores, la mayoría fuera de DB32 | todos | Remapear a la paleta maestra |
| Seis blancos casi iguales | `valki`, `spada`, `baston*` | Unificar en `#F0F0F0` |
| `#010101` en lugar de `#000000` | `axe` | Reemplazar por `#000000` |
| `#434846` duplicando `#434848` | escudos | Reemplazar por `#434848` |
| Bastones sin contorno negro | `baston*` | Decidir la regla (sección 4) |
| Hacha que toca el borde (99 px) | `axe` | Reducirla o recentrarla con 2 px de margen |
| Madera de dos tonos distintos | `axe`, `baston1` | Unificar la rampa |
| Grises cálidos en el hacha | `axe` | Pasar a la rampa de hierro o documentarlos |
| Sin paleta guardada | `baston1.2`, `baston2`, `baston3` | Asignar la paleta del proyecto |

---

## 10. Checklist antes de dar un sprite por terminado

- [ ] Lienzo de 100×100, dimensión mayor entre 88 y 96 px y margen de 2 px.
- [ ] Silueta legible en negro puro.
- [ ] Contorno exterior de 1 px según la regla de su familia.
- [ ] Luz desde arriba a la izquierda.
- [ ] Todos los colores pertenecen a la paleta maestra.
- [ ] Dentro del presupuesto de color (16 en objetos, 24 en personajes).
- [ ] Máximo 1 o 2 acentos saturados.
- [ ] Sin semitransparencias.
- [ ] Junto a los demás sprites de su familia, se ve parte del mismo juego.
