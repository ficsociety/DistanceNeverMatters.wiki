# Servidor de Sincronización

La función principal de nuestro servidor de sincronización es la de permitir la comunicación entre los distintos dispositivos de una partida mediante sockets, esta comunicación se realiza usando el código de partida. 

[[image/node-js.png]]
[[image/socket-io.png]]


Se trata de un servidor implementado con [Node JS](https://nodejs.org/es/) y [Socket.IO](https://socket.io/). Lo tendremos desplegado coma una App Engine en Google Cloud. Entre las funcionalidades que realiza, destacamos la siguientes:

- Crear conexión.
- Eliminar conexión.
- Entrar en una partida.
- Salir de una partida.
- Enviar movimiento de un jugador.
- Enviar resultado de una tirada de dados.
- Transmitir cuando el master abandona la partida para así forzar a los demás jugadores a salir.

En la parte cliente (nuestra aplicación Android), disponemos de una clase de utilidades para realizar cualquiera de estas acciones. Es importante destacar que el código de partida es importante para realizar las funcionalidades, excepto crear y eliminar la conexión,  ya que será el que nos permita agrupar a los jugadores por partidas.