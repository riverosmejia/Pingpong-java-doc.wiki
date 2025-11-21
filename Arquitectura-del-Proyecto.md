Arquitectura General

El proyecto está dividido en múltiples clases que interactúan entre sí para simular el juego en una interfaz gráfica basada en texto o VM.


Diagrama conceptual:
![alt](https://github.com/riverosmejia/Pingpong-java-doc/blob/main/public/fLN1Rkis4BphA_PMfQrH9CVWDNZjC_2Qf6cCfa6IurfSs7GfKY2fs4BGh-gjr_nOrpGfcv8JfAWk4cU6rCuiHNrs7grlQrLuwHN1LEB2OermV_ChJ61cJKULDp2x_UthvEgdBzT5yGtyo1TyKUZ8GMEbhcI3Ybp0Yw9Ymi4DIWql1V3r7TGyA4_W79wD5CLVIVCLQugQ2JGAExAdB9g5fmm-6y9pL8gnd_aM4LSPImpTRUyHQoK3zvTnj9R.png)

Flujo general

* Game inicializa todos los objetos.

* UI muestra el menú inicial.

* El usuario elige el modo (mejor de 10/20/30).

* Comienza el loop principal:

* Leer input.

* Mover jugadores.

* Actualizar pelota.

* Detectar colisiones.

* Revisar salidas de la cancha.

* Actualizar puntaje.

* Renderizar pantalla.

* Cuando alguien alcanza el puntaje objetivo → pantalla final.
