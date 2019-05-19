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
* **Configurar una partida:** Si tienes la suerte (o desgracia) de ser el máster, podrás elegir el mapa en el que jugar la partida y qué modelos vas a usar para tus NPCs. El resto de jugadores podrán elegir su avatar.
* **Tirar dados:** Sí, tirar dados reales te da una satisfacción difícil de reproducir con dados virtuales, pero no queremos que nadie sienta la tentación de falsear los resultados, ¿verdad? Con DNM podrás tirar dados y enviar los resultados al resto de miembros de la partida de forma automática.
* **Registrarte como usuario:** Será obligatorio registrarse con una cuenta de usuario o con la propia cuenta de Google en la aplicación, ya que sin haberse registrado previamente no será posible realizar las funciones mencionadas anteriormente, además se podrá:
    * _Suspender una partida en curso:_ Todos sabemos que preparar y configurar una partida es tedioso, así que te damos la posibilidad de guardar el estado de la sesión para reanudarlo con comodidad más adelante.

Además, contamos con nuestro propio [almacén de ideas](https://github.com/ficsociety/DistanceNeverMatters/wiki/Extensiones), donde guardamos las funcionalidades que podríamos añadir en un futuro.

### Requisitos y permisos
DNM necesita que el dispositivo tenga una cámara para funcionar. La cámara se convierte en la ventana que permite visualizar el desarrollo del juego, por lo que es un elemento indispensable. Se pedirá el permiso de acceso a la cámara para poder jugar. Será necesario procesar en tiempo real la preview de la cámara para ubicar los distintos elementos de Realidad Aumentada. También se da la posibilidad de descargar marcadores para imprimirlos y utilizarlos en el juego de tal forma que será otro permiso que la aplicación solicitará para poder realizar las descargas. 

## Equipo de desarrollo
DNM es una app desarrollada por el grupo FicSociety, formado por alumnos del Máster Universitario en Ingeniería Informática de la Universidad de A Coruña. Cada uno de nosotros se encarga de cumplir con un rol específico:
* **Eva Suárez García:** CEO. Principal desarrolladora en Unity+Vuforia para RA.
* **Ángel Niebla Montero:** CTO. Correcciones y mejoras sobre la aplicación para asegurar la correcta funcionalidad. (Implementación del inicio de sesión con Google y Firebase, implementación del servicio en segundo plano de actualización de partidas, almacenamiento en local de imágenes, cambio de idioma de la aplicación, implementacion del menu lateral, comunicacion con el backend)
* **Juan Pablo García Parra:** Implementación y despliegue de los servidor, backend y servidor de sincronización, en plataforma cloud. Implementación de interfaces en Android (crear partida).
* **Jose Antonio Rodríguez Fernández:** Social Media y APIs de terceros. Apoyo a otras áreas de implementación, pruebas y UX.
* **Rodrigo Dopazo Iglesias:** UX.
