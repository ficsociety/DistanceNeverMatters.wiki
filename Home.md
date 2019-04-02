# ¡Bienvenido a Distance Never Matters!
¿Cuántas veces te has visto en la situación de tener que cancelar una sesión de rol porque los jugadores no podían reunirse físicamente en un mismo lugar? Si la respuesta es "al menos una vez", ¡enhorabuena, esta app es para ti! 

Distance Never Matters (DNM) es una app para móviles y tablets Android pensada para ayudar a todos aquellos amantes del rol con dificultades para juntarse. Gracias a la Realidad Aumentada (RA), tú y tus compañeros podréis ver el mismo tablero aunque os separen kilómetros de distancia. 

¿Interesado? Sigue leyendo para saber todo lo que este proyecto puede aportarte.

## Funcionalidades
Con DNM podrás:
* **Crear y unirte a partidas:** El máster podrá crear una partida a la que se unirán el resto de jugadores.
    * Como una primera aproximación, se utilizará el sistema de Kahoot como referencia, en el que una persona crea el test y luego distribuye un código de acceso a los participantes.
    * Gracias a la conectividad de la aplicación con servicios de mensajería y redes sociales, podrás distribuir fácilmente el código de acceso con tus amigos. ¿Y si no tienes con quién rolear hoy? Seguro que hay más gente en tu situación. ¡Cuelga el código de acceso en tus redes sociales y crea una partida abierta!
* **Ver el tablero y los personajes en RA:** Todos los miembros de la partida podrán ver el mismo mapa sin necesidad de que todos lo tengan físicamente (¿qué gracia tendría poder ver desde el principio todo el mapa que vuestro máster ha preparado?). Además, podrás ver los personajes de todos los jugadores colocados en él, ¡incluso aunque no haya nada en tu mesa para marcar la posición de tus compañeros!
    * Esto será posible gracias al uso de marcadores.
* **Configurar una partida:** Si tienes la suerte (o desgracia) de ser el máster, podrás elegir el mapa en el que jugar la partida, qué parte de este mapa es visible y qué modelos vas a usar para tus NPCs. El resto de jugadores podrán elegir su avatar.
* **Descubrir el mapa progresivamente:** Porque todos sabemos que tapar perfectamente las partes del mapa que los jugadores no conocen es un reto para el máster, con DNM este podrá controlar qué partes son visibles en cada momento. 
* **Tirar dados:** Sí, tirar dados reales te da una satisfacción difícil de reproducir con dados virtuales, pero no queremos que nadie sienta la tentación de falsear los resultados, ¿verdad? Con DNM podrás tirar dados y enviar los resultados al resto de miembros de la partida de forma automática.
    * _Tirar dados sin RA:_ Eliges tus dados en la pantalla, pulsas "Tirar" y listo. Rápido y sencillo.
    * _Tirar dados con RA:_ Eliges tus dados, aparecen en tu pantalla mediante RA y los lanzas con el dedo o agitando el móvil. Para los que echen de menos ver dados rodando por el tablero. 
* **Registrarte como usuario:** Si creas una cuenta de usuario en la aplicación, contarás con algunas funcionalidades adicionales.
    * _Suspender una partida en curso:_ Todos sabemos que preparar y configurar una partida es tedioso, así que te damos la posibilidad de guardar el estado de la sesión para reanudarlo con comodidad más adelante.

Además, contamos con nuestro propio [almacén de ideas](https://github.com/ficsociety/DistanceNeverMatters/wiki/Extensiones), donde guardamos las funcionalidades que podríamos añadir en un futuro.

### Requisitos
DNM necesita que el dispositivo tenga una cámara para funcionar. La cámara se convierte en la ventana que permite visualizar el desarrollo del juego, por lo que es un elemento indispensable. No se guardarán vídeos ni imágenes, pero sí será necesario procesar en tiempo real la preview de la cámara para ubicar los distintos elementos de Realidad Aumentada.

## Equipo de desarrollo
DNM es una app desarrollada por el grupo FicSociety, formado por alumnos del Máster Universitario en Ingeniería Informática de la Universidad de A Coruña. Cada uno de nosotros se encarga de cumplir con un rol específico:
* **Eva Suárez García:** CEO. Además, colabora con el CTO en el desarrollo con Unity+Vuforia para RA.
* **Ángel Niebla Montero:** CTO. Se centra en el desarrollo con Unity+Vuforia para RA.
* **Juan Pablo García Parra:** Sensórica y geolocalización. Comunicación y sincronización entre dispositivos.
* **Jose Antonio Rodríguez Fernández:** Social Media y APIs de terceros. Apoyo a otras áreas de implementación, pruebas y UX.
* **Rodrigo Dopazo Iglesias:** UX.
