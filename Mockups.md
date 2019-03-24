# Mockups
En esta página pondremos los mockups que elaborados como parte del diseño previo a la implementación de la app.

## Log in
En la pantalla de inicio de sesión damos la opcion de iniciar sesion con un usuario registrado en el sistema o con los usuarios de Google, Facebook o Twitter.

<p align="center">
  <img src="image/mockups/login.PNG" width="375">
</p>

### Mockup en Android
<p align="center">
  <img src="image/mockups/login-android.png" width="375">
</p>

## Sign up
En la pantalla de Sign up podremos crearnos una nueva cuenta en la aplicación. Para ello, será necesario indicar un nombre de usuario, correo electrónico y contraseña.

<p align="center">
  <img src="image/mockups/sign-up.png" width="375">
</p>

## Pantalla principal
En la pantalla principal podemos ver la lista de partidas a las que el usuario está unido. Pueden filtrarse según el rol que cumpla el usuario (master/jugador) usando las pestañas de la parte superior. Además, el círculo a la izquierda de cada partida indica el estado de la misma:

* **Verde:** Activa y abierta (la partida está en curso y pueden unirse más jugadores).
* **Amarillo:** Activa y cerrada (la partida está en curso no pueden unirse más jugadores).
* **Rojo:** Suspendida.

<p align="center">
  <img src="image/mockups/principal.png" width="375">
</p>

El botón de inicio permite unirse a la partida si el usuario es un jugador o activarla si es el master. El botón **+** permite añadir una nueva partida a la lista, ya sea creándola o uniéndose a una existente, como puede verse en la siguiente imagen:

<p align="center">
  <img src="image/mockups/principal-add.png" width="375">
</p>

### Mockup en Android
<p align="center">
  <img src="image/mockups/principal-android.png" width="375">
</p>

### Detalles de una partida
Al pulsar en una partida de la lista sin ser en el botón de inicio, puede accederse a los detalles de dicha partida, incluyendo los participantes y si estos están activos en la partida. Además, desde esta pantalla puede invitarse a más gente (si el usuario tiene permisos para ello) o eliminar la partida. Esta última opción hace que el usuario abandone la partida si es un jugador o que se elimine por completo si es el master.

<p align="center">
  <img src="image/mockups/detalles-partida.png" width="375">
</p>


Además, el menú de la barra de app permite editar la información si el usuario es el master de la partida:

<p align="center">
  <img src="image/mockups/editar-detalles-partida.png" width="375">
</p>


### Mockup en Android
<p align="center">
  <img src="image/mockups/DetallesAndroid.png" width="375">
</p>

## Crear partida
En esta pantalla podemos crear una nueva partida, para ello realizaremos las siguientes acciones:

* Indicaremos un **nombre**, el cual será único.
* Mediante scroll horizontal seleccionaremos un **mapa** de los disponibles.
* Gestionaremos las relaciones **marcador - modelo**, con el bóton de "+" añadiremos una nueva.

<p align="center">
  <img src="image/mockups/crear-partida.PNG" width="375">
</p>

Para añadir una relación entre un marcador y un modelo tenemos que realizarlo en la siguiente pantalla (los marcadores y modelos ya utilizados no se mostrarán):

<p align="center">
  <img src="image/mockups/marcadores-modelos.PNG" width="375">
</p>

Después de crearse la partida correctamente nos mostrará el código para compartir:

<p align="center">
  <img src="image/mockups/codigo.PNG" width="375">
</p>

### Mockup en Android
<p align="center">
  <img src="image/mockups/crear-partida-android.jpg" width="375">
</p>


## Unirse a partida
En esta pantalla un jugador podrá insertar el código de un partida para unirse a ella. 
### Mockup en Android
<p align="center">
  <img src="image/mockups/Unirse.PNG" width="375">
</p>

## Otras pantallas

### Dados
En esta pantalla se mostrarán los dados diferentes dados disponibles en la aplicación. Dichos dados serán seleccionables y, mediante la entrada numérica situada justo debajo, podremos indicar cuántos dados de dicho tipo se van a emplear. También se podrán observar el conjunto de dados que se van a emplear en la caja de texto que aparece en pantalla. 

En la parte inferior de la pantalla tendremos en el botón para realizar la tirada de dados y se nos mostrará por pantalla el resultado obtenido. Mediante el uso del botón "ver desglose" se nos abrirá un pop-up con los resultados descompuestos de la tirada.

<p align="center">
  <img src="image/mockups/tirada-dados.png" width="375">
</p>

<p align="center">
  <img src="image/mockups/tirada-dados-popup.png" width="375">
</p>

#### Mockup en Android
<p align="center">
  <img src="image/mockups/tirada-dados-android.png" width="375">
</p>


### Mapa
En esta pantalla el master de la partida puede seleccionar las partes del mapa que son visibles para el resto de jugadores.
<p align="center">
  <img src="image/mockups/mapa.PNG" width="375">
</p>

### Compartir partida
Esta pantalla se generará una tenemos el código de la partida y pulsamos el botón de compartir. Se desplegarán diferentes opciones mediante las cuales podremos enviar el código a través de redes sociales, aplicaciones de mensajería o copiarlo al portapapeles entre otras. 
<p align="center">
  <img src="image/mockups/Compartir.PNG" width="375">
</p>

## Mockups para tablets y pantallas grandes
Dado que la aplicación puede beneficiarse del uso de tablets o pantallas grandes, hemos realizado algunos mockups de ejemplo para este tipo de dispositivos.

### Pantalla principal con detalles de una partida
<p align="center">
  <img src="image/mockups/tablet/main-tablet.png">
</p>

### Crear partida con pantalla de marcadores y modelos
<p align="center">
  <img src="image/mockups/tablet/crear-partida.png">
</p>

### Pantalla de juego y pantallas auxiliares
Mostramos la pantalla de juego en Unity, a la que en el equipo de desarrollo nos referimos cariñosamente como "Limbo" (de ahí la representación con la imagen de la izquierda) junto con las pantallas de tirada de dados y edición de mapa. Nótese como en la barra de la app se ha dispuesto un botón para poder cambiar de los dados al mapa y viceversa.

<p align="center">
  <img src="image/mockups/tablet/limbo-dados.png">
</p>

<p align="center">
  <img src="image/mockups/tablet/limbo-mapa.png">
</p>