# The Fusion

Videojuego 2D de acción y exploración desarrollado en Unity como entrega final (Evaluación 4).

| Dato | Detalle |
| --- | --- |
| Asignatura | TILE22 Desarrollo de Video Juegos, INACAP |
| Docente | Nilson Guerra |
| Alumno | Dantes Burgos |
| Motor | Unity 6000.4.5f1 (URP 17.4.0, Input System 1.19.0) |
| Plataforma | Web (Unity Play) y PC |
| Escena principal | `Assets/Scenes/SampleScene.unity` |

Tras un cataclismo que fusionó varios mundos, el jugador recorre tres regiones, consigue elementos, derrota a tres jefes y viaja entre fogatas para completar el juego.

## Cómo se juega

| Control | Acción |
|---|---|
| A / D | Moverse |
| Espacio | Saltar |
| Click izquierdo | Ataque básico (Caballero: cuerpo a cuerpo, Cyber 10: a distancia) |
| Mantener click izquierdo 1 s y soltar | Ataque cargado: daño x2 y mayor alcance |
| S en el aire | Picada: cae rápido y al aterrizar daña a los enemigos cercanos (daño x2) |
| Click derecho (toque rápido) | Gancho hacia el mouse (una vez conseguido en su cofre) |
| Mantener click derecho | Bloquear (guardia) |
| E / Q | Ataque elemental / Definitiva |
| F | Cambiar de elemento |
| W | Interactuar (cofres, tienda, fogatas) |
| Menú de pausa | Inventario, opciones, tienda, mapa y cambio de personaje |

**Objetivo:** derrotar a los tres jefes (Martial Hero, Evil Wizard y Medieval King). Al caer el último aparece la pantalla "JUEGO COMPLETADO". Si el jugador muere aparece "HAS MUERTO" con las opciones Reintentar (reaparece en la última fogata) y Volver al inicio.

**Interfaz:** barra de vida (roja), barra de bloqueo (amarilla, 2 cargas que se recargan solas), barra de definitiva (azul) y monedas.

## Sistemas implementados

- **Tres zonas:** central, bosque (izquierda) y nieve (derecha), con un jefe elemental en cada una (1000, 1500 y 3000 de vida).
- **Elementos y jefes:** cada jefe entrega un elemento al ser derrotado (cofre sellado hasta vencerlo). Los elementos también se compran en la tienda una vez derrotado el jefe correspondiente.
- **Enemigos con comportamiento:** patrulla, persecución y ataque; evitan bordes y paredes. Hay variantes voladoras.
- **Combate:** ataque básico, elemental (E), definitiva (Q, con enfriamiento de 8 s) y bloqueo (2 golpes seguidos, 6 s de recarga por carga).
- **Tienda (Bandit Light):** mejoras de daño (click, elemental, definitiva), vida (máximo 20) y Té del viajero (12 monedas).
- **Fogatas azul/violeta:** se encienden con W, curan, y son punto de reaparición tras morir.
- **Viaje rápido:** desde una fogata encendida, el botón MAPA del menú permite viajar a otra fogata encendida. Cuesta 5 Té del viajero (los cofres dan de 2 a 5).
- **Cristal de los reinos:** se obtiene en el cofre junto a Medieval King y permite viajar sin gastar té.
- **Cofres:** entregan monedas y té. Hay cofres de jefe y un cofre del gancho.
- **Cinemáticas y tutorial** al inicio, y entrada de cada jefe con su propia música.

## Cobertura del GDD (versión del 15/09/2026)

| Mecánica del GDD | Estado | Explicación |
|---|---|---|
| Movimiento A/D, 5 u/s | Implementado, ajustado | Quedó en 7 u/s: con los mapas grandes se sentía lento. |
| Salto con espacio, 2 u de altura | Implementado, ajustado | Altura ajustada a la sensación de juego y a las plataformas del nivel. |
| Dash (Shift), 4 u, 1 s de enfriamiento | Cambiado | Se reemplazó por una picada (tecla S en el aire) que cae a 28 u/s, es invulnerable mientras cae y daña con onda de 2,4 u al aterrizar. Enfriamiento de 1 s, como el dash del GDD. |
| Ataque básico, 15 de daño | Implementado, cambiado | El daño empieza en 1 y sube hasta 10 con mejoras de tienda, porque los jefes tienen cientos de vida. |
| Ataque cargado (mantener click, 1 s) | Implementado, ajustado | Mantener 1 s y soltar da daño x2 (el GDD decía 30 contra 15, la misma proporción) y un alcance 1,6 veces mayor. Además existen el ataque elemental (E) y la definitiva (Q). |
| Parry (click derecho, ventana de 0,3 s) | Implementado, cambiado | Pasó a ser un bloqueo que se activa manteniendo click derecho, con 2 cargas que se recargan. El toque rápido del mismo botón lanza el gancho. |
| Enemigo "No muerto" (40 de vida, patrulla 6 u a 2 u/s, 15 de daño) | Cambiado | Se usaron bandidos, slimes, ratas, murciélagos y mímicos con patrulla, persecución y ataque. Los valores son distintos. |
| Cristal Igdrazil (teletransporte sin gastar recursos) | Implementado, adaptado | Es el Cristal de los reinos (cofre de Medieval King). Funciona entre fogatas encendidas. Se agregó el Té del viajero como alternativa consumible. |
| Región helada (barra de frío, 5 de daño/s) | Parcial | Existe la zona de nieve con su jefe, pero sin barra de frío. |
| Región volcánica (lava, 5 de daño/s) | **No implementado** | No se hizo la región; existen zonas de daño genéricas. |
| Bosque salvaje (−20 % de velocidad) | Parcial | Existe el bosque con su jefe, sin ralentización. |
| El cruce (zona segura) | Parcial | La zona central funciona como zona de inicio, sin regla especial de invulnerabilidad. |
| 4 vidas / 9 al mejorar, intentos ilimitados | Cambiado | Se usa una barra de vida (máximo 20 con mejoras) y reintentos ilimitados con reaparición en la última fogata. |
| Puntaje por enemigos y cofres (50–100) | Cambiado | Se usan monedas, que se gastan en la tienda. |
| Progresión por salas, +20 % de estadísticas | Cambiado | El mundo es continuo, con tres zonas y jefes de dificultad creciente. |
| Final: derrotar al jefe final | Implementado | Se completa al derrotar a los tres jefes. |
| Sistema de guardado de partidas | **No implementado** | Por tiempo. |
| Cambio de 4 personajes y 13 niveles (fuera del alcance desde el GDD) | Fuera de alcance | Hay 2 personajes (Caballero y Cyber 10) y 3 zonas. |

## Estructura del código

- `Mechanics/`: jugador, combate, enemigos, jefes, cofres, `Bonfire` (fogatas), `PlayerGuard` (bloqueo), `PlayerUpgrades` y `TravelerInventory` (estado de mejoras y té), `BossProgress` (jefes derrotados).
- `UI/`: HUD, barras (`PlayerBars`), menús, tienda, mapa de viaje (`TravelMapUI`), diálogos y pantalla final.
- `Model/`: `PlatformerModel`, que guarda el estado compartido de la partida.

## Cómo ejecutar

- **Versión web:** (pegar aquí el link de Unity Play).
- **Desde el editor:** `Unity Hub → Add → Add project from disk`, abrir con Unity 6000.4.5f1, cargar `Assets/Scenes/SampleScene.unity` y pulsar Play. La primera importación puede tardar varios minutos.
- Las carpetas `Library/`, `Temp/`, `Logs/`, `UserSettings/` y `obj/` no se incluyen: Unity las regenera.

## Recursos y créditos

- **Unity 2D Platformer**: plantilla base de Unity Technologies.
- **Hero Knight, 2D Pixel Art**: Sven Thole.
- **Pixel Art Platformer, Village Props**: Cainos.
- **Cartoon FX Remaster** (efectos de los jefes), **Mod Assets**: Unity Technologies y terceros.
- **TextMesh Pro / LiberationSans**: SIL Open Font License 1.1 (ver `Assets/ThirdPartyNotice.txt`).
