# Shin Megami Tensei: Devil Summoner 2 — Raidou Kuzunoha vs. King Abaddon — Traducción al español

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/playstation-2/shin-megami-tensei-devil-summoner-2-raidou-kuzunoha-vs-king-abaddon)**.

Traducción al **español de España** de *Shin Megami Tensei: Devil Summoner 2 — Raidou Kuzunoha vs.
King Abaddon* (PlayStation 2, 2009), el RPG de acción de Atlus ambientado en la Tokio de la era
Taisho: Raidou Kuzunoha, el decimocuarto de su linaje, y su gato Gouto investigan desde la Agencia de
Detectives Narumi una serie de sucesos que lleva hasta el Rey Abaddon. Nunca salió en español.

Se ha traducido **desde la versión americana en inglés** (no desde el japonés), con una biblia de
términos propia para personajes, lugares, demonios, habilidades y objetos.

La traducción se reparte como **parche**: no incluye el juego. Necesitas tu propia copia de la
versión USA para aplicarlo.

## Estado

Última versión: **[v1.0 — Primera versión](../../releases/tag/v1.0)**.

| Parte | Estado |
|---|---|
| Diálogos, escenas y PNJ | Traducidos (unos 36.600 textos únicos, revisados) |
| Conversaciones y negociación con demonios | Traducidas |
| Menús, ayudas, agencia, tiendas, Gouma-Den, tarjeta de memoria | Traducidos |
| Demonios, habilidades, objetos, razas, lugares, encargos | Traducidos (unas 2.100 cadenas de tablas) |
| Mensajes de combate y resultados | Traducidos |
| Texto dentro de imágenes | 170 imágenes rehechas (título, pantalla de nombre, combate, resultados, menús, mapas, nombres de zona, rótulos de caso y de capítulo, tiendas, guardado) |
| Caracteres españoles | **á é í ó ú ü ñ Á É Í Ó Ú Ü Ñ ¡ ¿** en la fuente del juego |
| Revisión durante una partida | Parcial (ver abajo) |

Decisiones de traducción: los nombres japoneses de personas y lugares se conservan con sus sufijos
(Tsukudo-Cho, Konnou-Ya), igual que Gouma-Den, la Yatagarasu, los Mushibito y los nombres de demonios
y hechizos de la saga (Agi, Zio, Dia…). Los *Devil Summoners* son **invocadores de demonios**; *Magnetite*
es **Magnetita (MAG)**; *Teito* es **la Capital**. Las órdenes de demonio pasan a adjetivos (**Ígneo,
Gélido, Voltaico, Eólico, Técnico, Pagano**) para que funcionen detrás del nombre («¡Ha aparecido
Pixie Técnico!»). Las siglas son **PS / NV**.

Se mantienen a propósito en inglés el logotipo, el título de la primera parte (*The Soulless Army*),
los vídeos (la canción del capítulo 1 lleva la letra en inglés incrustada) y el aviso de derechos.

### Comprobaciones y trabajo pendiente

Se ha jugado en emulador (PCSX2) desde el arranque en frío y con partida nueva, en cuatro rondas:

- título, Ajustes y vibración, aviso de la partida de la primera parte, pantalla de nombre con letras
  españolas;
- el prólogo entero: la ceremonia, el tutorial y los seis combates de prueba completos, con sus
  órdenes y ayudas, demonios, objetos, derrota, victoria, resultados y subidas de nivel con reparto de
  puntos;
- guardado en la tarjeta, reinicio y carga de la partida;
- el capítulo 1 hasta la Agencia de Detectives Narumi (menú, azotea, cuaderno), la calle de
  Tsukudo-Cho, el mapa local y la tienda Konnou-Ya.

Una auditoría automática comprueba en la imagen final el tamaño de cada texto frente a la memoria
donde lo carga el juego, los límites de cada cuadro, la fuente y los cambios del ejecutable. El parche
se ha aplicado sobre el ISO USA original y el resultado coincide byte a byte con la imagen probada.

**No se ha jugado el juego entero**: solo el principio. No se han visto en pantalla el mapa de la
ciudad, el COMP con la lista de demonios, el tablón de encargos, la conversación y negociación con
demonios, la fusión en Gouma-Den, el resto de capítulos ni el final. Esos textos están traducidos y
medidos con la fuente del juego, pero sin comprobar en partida.

**No se ha probado en una PS2 real.** La traducción y su revisión se han hecho con asistencia de IA, sin
revisores humanos independientes.

Si encuentras un texto cortado, en inglés o un error, abre una incidencia con una captura.

## Cómo aplicar el parche

1. Descarga el parche `.xdelta` de la sección **[Releases](../../releases)**.
2. Consigue tu copia del juego en versión **USA** (SLUS-21845), como imagen ISO completa.
3. **Comprueba que tu copia es la correcta** antes de nada:

   | | |
   |---|---|
   | Archivo | `Shin Megami Tensei - Devil Summoner 2 - Raidou Kuzunoha vs. King Abaddon (USA).iso` |
   | Tamaño | 3.853.156.352 bytes |
   | MD5 | `424bce97a7921a4bc60abe3f3e1f7a10` |
   | SHA-1 | `931f076a7c2a02e23a72f19c53bb64442d96fcc8` |

   ```bash
   md5sum "Shin Megami Tensei - Devil Summoner 2 - Raidou Kuzunoha vs. King Abaddon (USA).iso"     # Linux
   md5 "Shin Megami Tensei - Devil Summoner 2 - Raidou Kuzunoha vs. King Abaddon (USA).iso"        # macOS
   CertUtil -hashfile "Shin Megami Tensei - Devil Summoner 2 - Raidou Kuzunoha vs. King Abaddon (USA).iso" MD5   # Windows
   ```

   Si no coincide, el parche fallará o dará un resultado corrupto.
4. Aplica el parche con una de estas herramientas:
   - **Windows**: [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)
   - **Linux / macOS**: `xdelta3 -d -s "Shin Megami Tensei - Devil Summoner 2 - Raidou Kuzunoha vs. King Abaddon (USA).iso" shin-megami-tensei-devil-summoner-2-traduccion-es-v1.0.xdelta "Shin Megami Tensei - Devil Summoner 2 (ES).iso"`
5. Comprueba que el ISO resultante tiene MD5 **`49434d8ae6d77e544ad530d2fa6bd3e7`**.
6. Carga el ISO resultante en tu emulador (PCSX2) o en tu método habitual para PS2.

Aplica el parche sobre el **ISO USA original**, no sobre uno ya traducido.

## Aviso

Este proyecto es una traducción hecha por afición, sin ánimo de lucro y sin relación alguna con
Atlus ni con SEGA. Aquí no se distribuye el juego ni ninguna parte de él: solo un parche que
modifica una copia que ya tengas.

Si eres el titular de los derechos y quieres que retire esto, abre una incidencia y lo hago.
