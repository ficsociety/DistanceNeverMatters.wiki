# Almacén de ideas
He aquí nuestra lista de funcionalidades que, sin ser parte del núcleo de la aplicación, podríamos plantearnos desarrollar en un futuro:
* **Descubrir el mapa progresivamente:** Porque todos sabemos que tapar perfectamente las partes del mapa que los jugadores no conocen es un reto para el máster, con DNM este podrá controlar qué partes son visibles en cada momento. 
* **Tirar dados con RA:** Eliges tus dados, aparecen en tu pantalla mediante RA y los lanzas con el dedo o agitando el móvil. Para los que echen de menos ver dados rodando por el tablero. 
* **Incluir una lista de amigos en la propia aplicación:** Así, en vez de tener que distribuir un código, podrían enviarse notificaciones directas.
* **Mostrar distintas partes del mapa a distintos jugadores:** Podría resultar de utilidad cuando los jugadores toman caminos distintos.
* **Escenario 3D:** Hasta ahora el planteamiento supone mostrar un mapa como una imagen, pero ¿no quedaría bien tener un escenario en 3D? Esto podría tener una complejidad considerable, por lo que una primera aproximación podría utilizar algún tipo de "mapa de alturas" para elevar o hundir casillas del tablero en bloque.
* **Mostrar condiciones climáticas en la escena:** El máster podría elegir el clima, o incluso podría considerarse consultar el tiempo a través de Internet y reproducirlo en la escena.
* **Escanear objetos reales y generar modelos a partir de ellos que puedan usarse como avatares:** Sabemos que existen algunos estudios al respecto, pero habría que comprobar si es viable aplicarlo en nuestro caso.
* **Pantalla de gestión:** En principio, para que el máster pueda gestionar la vida de cada jugador y de los NPCs fácilmente. Los jugadores tendrían un acceso restringido a esta información.
* **Lista de amigos:** Porque es más rápido seleccionar a tus amigos para invitarlos a la partida que tener que pasarles un código por algún otro medio.
* **Registro de usuario con Facebook o Twitter:** Habilitar el registro de usuarios a través de redes sociales como Twitter o Facebook.

# Puntos débiles
Mentiríamos si dijéramos que nuestra app no tiene ningún aspecto mejorable. Vamos a mencionar algunos:
* **Escasez de modelos:** Aunque en un principio pensábamos incluir más, debido a problemas de tamaño de la app hemos terminado incluyendo pocos. Una posible forma de solucionar esto sería almacenando los modelos en la nube para descargarlos a posteriori.
* **Frecuencia de sincronización:** Actualmente las posiciones se actualizan cada medio segundo. Esto no es suficiente para un movimiento fluido, pero debido a limitaciones económicas no hemos aumentado dicha frecuencia. También podríamos tratar de solventarlo haciendo el movimiento de una posición a otra desde Unity, en vez de simplemente "teletransportar" los modelos a su nueva posición.
* **Escala de los modelos y mapas:** Su tamaño es fijo con respecto al tamaño del marcador, cuando podría ser ventajoso dar la opción de ajustar su escala en tiempo de ejecución para tener un tamaño adecuado a la pantalla del dispositivo que se esté usando.
* **Diseño de interfaz en tablets:** Por limitaciones de tiempo, la interfaz es igual en móviles y tablets, lo que nos deja con una interfaz poco adecuada para estas últimas.
* **Bug gráfico:** A veces, al volver a la pantalla de Unity desde la de dados, los fabs se cortan.
* **Vuforia:** A veces Vuforia no es capaz de iniciarse. Volver a abrir la partida suele solucionar el problema.