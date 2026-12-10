# Let's Go — qué sale de PokéAPI y qué está tocado

Todo lo de `lets-go-pikachu-lets-go-eevee/` viene de **PokeAPI/sprites** tal cual.
Aquí se anota lo que **no**, para que una resincronización no lo pise sin querer.

---

## Archivos ALIGERADOS a mano — 10-dic-2026

**jsDelivr no sirve ningún archivo de más de 20 MB.** Devuelve 403 con el texto
«File size exceeded the configured limit of 20 MB», así que esas casillas salían en
blanco en la app y el descargador las contaba como fallidas para siempre.

Son los cuatro de la familia Grimer, y no pesaban por estar mal comprimidos sino por
**durar muchísimo**: 960 fotogramas, o sea **32 segundos** de animación, cuando un
Pokémon normal de esta carpeta tiene 34 fotogramas y unos 740 kB.

**Lo que se hizo: quitar UNO DE CADA CUATRO fotogramas y sumarle su retardo al que se
queda.** La animación dura exactamente lo mismo (31,96 s contra 32) y va a la misma
velocidad; solo pasa de 30 a 22,5 imágenes por segundo. **No se pierde ni un color**:
mismo lienzo de 384×384, misma paleta, misma transparencia, y los 720 fotogramas que
quedan son idénticos píxel a píxel a los originales.

| Archivo | Antes | Ahora | Fotogramas | Qué es |
|---|---|---|---|---|
| `88.gif` | 24,1 MB | 18,5 MB | 960 → 720 | Grimer |
| `shiny/88.gif` | 24,4 MB | 18,7 MB | 960 → 720 | Grimer variocolor |
| `10112.gif` | 22,9 MB | 17,6 MB | 960 → 720 | Grimer de Alola |
| `shiny/10112.gif` | 23,2 MB | 17,8 MB | 960 → 720 | Grimer de Alola variocolor |

**El mayor se queda a 1,3 MB del límite.** Si algún día se rehace alguno o entra una
versión nueva, hay que volver a mirarlo. Con uno de cada tres bajarían a unos 16,5 MB,
a 20 imágenes por segundo.

### Cómo rehacerlo

Con `gifsicle`, seleccionando los fotogramas que se quedan y dándole a cada uno el
retardo sumado, en centésimas:

```
gifsicle --careful -U entrada.gif '#0' -d7 '#1' -d6 '#2' -d7 … -o salida.gif
```

**SIN `-O`, `-O1` ni `-O2`.** Optimizar reordena la paleta y mueve el índice de
transparencia: ahorra 0,2 MB y **cambia los píxeles hasta 140 de 255**. Comprobado el
10-dic-2026. Sin optimizar, la comparación píxel a píxel de los fotogramas conservados
da **cero diferencias**.

---

## Archivos que SOBRAN

`10158.gif` / `10158.webp` y `10159.gif` / `10159.webp` son el **Pikachu inicial** y el
**Eevee inicial**, los compañeros de Let's Go. Están en el repo y la app **todavía no los
pide**, aunque son formas de verdad: modelo más pequeño en el Pikachu, pelaje más claro
en el Eevee, estadísticas más altas y no pueden ser variocolor. WikiDex los dibuja en su
Pokédex de Kanto de estos juegos. Es el único hueco que quedó abierto en el cotejo de
Pokédex del 10-dic-2026.
