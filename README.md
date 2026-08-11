# 🎮 Misión Palabras

Juego educativo de una sola página (`index.html`) para practicar **Parónimas** y **Polisémicas**.

**Creado por:** Danilo Orozco — Grado 5.º — INTERCODECOL

> 📄 También está disponible el manual en PDF: [`Manual-Mision-Palabras.pdf`](Manual-Mision-Palabras.pdf)

---

## 1. ¿Qué es Misión Palabras?

Un quiz contra el reloj donde el jugador ve una palabra (o par de palabras) y debe decidir a qué categoría pertenece:

- **📘 Parónimas:** dos palabras distintas que se escriben o suenan parecido, pero significan cosas diferentes. Ejemplo: *actitud* / *aptitud*.
- **📗 Polisémicas:** una misma palabra que tiene varios significados distintos según el contexto. Ejemplo: *banco* = asiento o entidad financiera.

## 2. Cómo abrir el juego

1. Ir a esta carpeta y hacer doble clic en `index.html`.
2. Se abre automáticamente en el navegador (Chrome, Edge, Firefox, etc.).

No necesita instalación ni internet: todo (palabras, sonidos, estilos) está en ese único archivo.

## 3. Modos de juego

| Modo | Descripción |
|---|---|
| 🧍 Un jugador | Una persona juega y compite contra el reloj por el mejor puntaje. |
| 👥 Varios jugadores (competir) | De 2 a 4 jugadores compiten por turnos, cada uno con su propio puntaje y vidas. |

## 4. Paso a paso — Modo Un Jugador

1. Elegir **🧍 Un jugador**.
2. Escribir el nombre y presionar **🚀 Continuar**.
3. Leer el **tutorial** (explica parónimas/polisémicas y el truco para no adivinar).
4. Presionar **🚀 Comenzar juego**.
5. Responder 40 preguntas (elegidas al azar de un banco de 60), 15 segundos cada una.
6. Acertar suma 10 puntos; fallar o agotar el tiempo resta 5 puntos y quita una vida (3 en total).
7. Al terminar, aparece el **repaso** de las palabras falladas con su explicación.
8. **🏆 Ver mi certificado** genera el diploma con el nombre y puntaje final, con confeti.

## 5. Paso a paso — Modo Competencia

1. Elegir **👥 Varios jugadores (competir)**.
2. Elegir cuántos jugadores (2, 3 o 4).
3. Escribir el nombre de cada jugador y presionar **🚀 Continuar**.
4. Leer el tutorial y presionar **🚀 Comenzar juego**.
5. El juego indica de quién es el turno ("🎯 Turno de: ..."); cada jugador tiene su propio mazo de 40 preguntas.
6. El **marcador en vivo** muestra nombre, puntos y vidas (❤️) de todos, resaltando al jugador en turno.
7. Un jugador sin vidas queda **eliminado** (tarjeta atenuada) y el juego sigue con los demás.
8. Al terminar todos, aparece la **tabla de posiciones** con medallas 🥇🥈🥉.
9. Se puede repasar las palabras falladas de cualquier jugador con el menú desplegable.
10. **🏆 Ver certificado del campeón** genera el diploma de quien obtuvo más puntos.

## 6. El "truco" para no adivinar

Antes, las parónimas siempre se mostraban como `palabra1 / palabra2` y las polisémicas como una sola palabra — eso permitía adivinar solo contando si había una barra "/". Ahora **todas** las preguntas usan el mismo formato `algo / algo`:

- Dos palabras **diferentes** que se parecen → **Parónima**. Ej: `cocer / coser`.
- La **misma palabra repetida** con dos significados → **Polisémica**. Ej: `banco (asiento) / banco (entidad financiera)`.

Así hay que leer y comparar, no memorizar un patrón visual.

## 7. Elementos de la pantalla de juego

| Elemento | Qué muestra |
|---|---|
| ⭐ Puntos | Puntaje acumulado. |
| ❤️ Vidas | Vidas restantes (empieza en 3). |
| ⏱️ Tiempo | Segundos restantes (15s); se pone rojo en los últimos 5. |
| 📚 Pregunta | Número de pregunta actual sobre el total (X/40). |
| Barra de progreso | Avance visual de la partida. |
| Marcador de jugadores | (Solo competencia) tarjetas de cada jugador, resaltando el turno. |

## 8. Botones de navegación

| Botón | Qué hace |
|---|---|
| 🔄 Reiniciar | Empieza de nuevo la partida actual. |
| 🏠 Volver al inicio | Sale de la partida y vuelve a la selección de modo. |

## 9. Banco de palabras

60 palabras en total: 30 pares de parónimas + 30 palabras polisémicas. Cada partida elige **40 al azar**, así que no siempre se repiten las mismas.

Para agregar una palabra nueva: en `index.html`, dentro de `const preguntas = [ ... ]`, copiar un bloque existente y cambiar sus 4 datos:

```js
{texto:"cocer / coser", pista:"Una significa cocinar y la otra unir telas.", tipo:"paronima", explicacion:"«cocer» y «coser» son parónimas..."}
```

- `texto`: lo que se muestra en pantalla.
- `pista`: la ayuda debajo de la palabra.
- `tipo`: `"paronima"` o `"polisemica"` (la respuesta correcta).
- `explicacion`: el porqué, que se muestra al responder.

## 10. Estructura del código

Todo vive en `index.html`, dividido en tres partes:

1. **`<style>`**: apariencia del juego (colores, tarjetas, animaciones).
2. **`<body>`**: las pantallas (inicio, configuración, tutorial, juego, repaso, ranking, diploma) — todas existen a la vez en el HTML y se muestran/ocultan con JavaScript.
3. **`<script>`**: la lógica, con todas las funciones nombradas y comentadas en español. Principales bloques:
   - **Utilidades generales**: mezclar preguntas, sonidos, confeti, cambiar de pantalla.
   - **Modo Un Jugador**: `iniciarJuegoIndividual`, `cargarPregunta`, `responder`, `terminarJuego`, `irADiploma`.
   - **Modo Competencia**: `iniciarJuegoGrupal`, `siguienteTurno`, `cargarPreguntaDelTurno`, `responderGrupal`, `terminarJuegoGrupal`, `mostrarClasificacion`.
   - **Navegación**: `irAlInicio`, `reiniciarJuego`.

## 11. Historial de mejoras construidas

| Versión | Qué se agregó |
|---|---|
| 1 | Juego original: 40 preguntas fijas, puntaje, vidas, cronómetro y diploma. |
| 2 | Se corrigió que se pudiera adivinar por el formato de la pregunta; se agregó tutorial, nombre del jugador, repaso de falladas, sonidos, confeti y explicaciones más detalladas; se corrigió un error que permitía responder dos veces la misma pregunta. |
| 3 | Se agregó el modo Competencia (2 a 4 jugadores, turnos, marcador en vivo, ranking, certificado del campeón). |
| 4 | Botón "Volver al inicio", tipografía más amigable, banco de palabras ampliado de 40 a 60. |
| 5 | Funciones y variables traducidas al español, código documentado con comentarios, y este manual. |

## Créditos

Juego creado por **Danilo Orozco** — Grado 5.º — INTERCODECOL.
