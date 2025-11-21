## Descripción

La clase Game es el núcleo del sistema, encargada de:

1. Inicializar todos los objetos.

2. Controlar el loop principal.

3. Procesar entrada del usuario.

4. Gestionar colisiones, puntajes y estados del juego.

## Inicialización

La clase crea:

player1, player2

ball

ui

score

Parámetros: width, height, maxScore

## Loop principal (explicado paso a paso)

### 1. Mostrar menú inicial
La UI pide al jugador escoger “Mejor de 10 / 20 / 30”.

### 2. Reset inicial de la pelota y puntaje.

### 3. Inicio del ciclo infinito:

Input

Jugador 1: teclas W y S

Jugador 2: ↑ y ↓

Se llama player.setDirection().

### Actualización de jugadores

player.update():

Borra la paleta anterior.

Calcula la nueva posición.

La mantiene dentro de límites.

### Detectar si la pelota salió

Si la pelota tocó izquierda → punto para jugador 2
Si tocó derecha → punto para jugador 1
Luego ball.reset().

### Actualizar pelota

ball.update():

Movimiento en x,y

Rebote en techo y piso

Colisiones con palas

### Colisión con Players

Si se solapan y la pelota va hacia esa pala:

invertir dx

### Dibujar todo

Jugadores

Pelota

Puntaje

### Comprobar ganador

Si alguien llega al maxScore, se muestra pantalla final.

Sys.wait(4) regula la velocidad.