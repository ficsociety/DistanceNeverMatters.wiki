# Services
Utilizaremos servicios para tareas largas que deseamos que se ejecuten en segundo plano en la aplicación:
* **Conexión con el backend:** se utiliza para sincronizar las partidas en ejecución entre los distintos jugadores.
* **Firebase:** utilizado para gestionar el envío de notificaciones alertando a los usuarios cuando se cambie el estado de una partida a la que están unidos. Para ello es necesario un servicio que extienda FirebaseMessagingService para recibir notificaciones.
* **Actualización automática de las partidas:** las partidas serán actualizadas automáticamente cada diez segundos. Su función principal es refrescar el estado de las partidas, de esta forma el usuario no tiene que actualizar de forma manual para saber si una partida ya comenzó.

# Activities
En esta sección describiremos las actividades identificadas y las tareas generales que deberán realizar en las diferentes fases de su ciclo de vida. Si alguna fase no se menciona, es porque no se hacen tareas particulares en ella.

## Diagrama de actividades
En este diagrama puede verse cómo se puede navegar de una actividad a otra. Las flechas de retorno indica que existe un botón o algún otro medio específico para volver a la actividad, probablemente provocando algún cambio en la misma (por ejemplo, añadir una partida a la pantalla principal).
[[image/diagramas/activities.png]]

## Ciclo de vida de actividades
* **Log in:** 
  * _onCreate:_ restaurar estado de la interfaz si el usuario había introducido algún dato e inicializar una instancia de Firebase para la autenticación del usuario.
  * _onStart:_ comprobar si el usuario ya ha iniciado sesión.
  * _onStop:_ guardar estado de la interfaz si el usuario había introducido algún dato.
* **Sign up:**
  * _onCreate:_ restaurar estado de la interfaz si el usuario había introducido algún dato.
  * _onStop:_ guardar estado de la interfaz si el usuario había introducido algún dato.
* **Pantalla principal:**
  * _onCreate:_ lanzar servicio de conexión con el backend, recuperar los datos de las partida del usuario y rellenar la lista de la vista con estos datos.
  * _onResume:_ activar proceso de sincronización con el backend para mantener actualizado el estado de las partidas.
  * _onPause:_ desactivar proceso de sincronización.
* **Detalles de partida:**
  * _onCreate:_ recuperar datos de la partida seleccionada y rellenar la UI con dichos datos.
* **Editar detalles de partida:**
  * _onCreate:_ rellenar la UI con los datos de la partida o restaurar las modificaciones que haya introducido el usuario.
  * _onStop:_ guardar estado de la UI.
* **Crear partida:**
  * _onCreate:_ recuperar del backend los mapas disponibles.
  * _onRestart:_ actualizar los datos de la partida, en particular el par marcador-modelo añadido.
  * _onStop:_ guardar datos introducidos por el usuario.
* **Marcadores-Modelos:**
  * _onCreate:_ recuperar los marcadores y modelos del backend, mostrando únicamente los que no se han seleccionado con anterioridad.
  * _onRestart:_ filtrar los marcadores y modelos. Se espera que el usuario vaya pasando de esta actividad a la anterior para ir añadiendo los pares marcador-modelo. En vez de destruir esta actividad, la idea es pararla para no pedir los datos al backend de cada vez, sino filtrar los que ya hemos recuperado.
* **Partida creada:**
  * _onCreate:_ generar o restaurar el código que compartiremos con los invitados a la partida.
  * _onStop:_ guardar el código generado.
* **Unirse a partida:** en esta actividad sólo se llevará a cabo la gestión de UI habitual que gestiona directamente Android.
* **Unity AR:**
  * _onCreate:_ iniciar todos los componentes relacionados con Unity para poder cargar el mapa.
  * _onResume:_ activar sincronización con backend para mantener el estado de la partida actualizado. Inicializar uso de la cámara.
  * _onPause:_ desactivar sincronización y liberar cámara.
  * _onStop:_ guardar información de personajes (esta información sobre marcadores-modelos no va a variar durante una misma partida, por lo que puede guardarse para cuando el usuario vuelva a la pantalla).
* **Mapa:**
  * _onCreate:_ iniciar todos los componentes relacionados con Unity para poder cargar la edición de las partes visibles del mapa.
  * _onResume:_ sincronizar con el backend para actualizar las partes que están visibles en el mapa.
  * _onPause:_ desactivar sincronización.
* **Tirada dados:** En esta actividad se hará la gestión habitual de Android para la UI.
  * Otra posibilidad sería restablecer la UI a su estado original una vez el usuario sale de la actividad tras hacer su tirada. De hacer esto podría ser conveniente añadir un historial de tiradas.

## Tareas en segundo plano
* **Log in:** AsyncTask para guardar el token del usuario en nuestra BD una vez autenticado.
* **Pantalla principal:** Utilizaremos AsyncTask para varias tareas distintas:
  * Recuperar de nuestra BD algunas de las partidas del usuario (10-20) al entrar en la actividad o en una de las tabs por primera vez.
  * Recuperar progresivamente de nuestra BD más partidas del usuario a medida que vaya bajando en la lista.
  * Actualización periódica del estado de las partidas.
* **Detalles de partida:** AsyncTask para cargar los datos de la partida.
* **Crear partida:** AsyncTask para cargar las previews de los mapas.
* **Marcadores-Modelos:** AsyncTask para cargar las previews de los marcadores y los modelos de forma progresiva.

## Paso a Fragments
Tras la primera aproximación con actividades que acabamos de describir, pasamos a organizar la app mediante Fragments, que nos resultarán de gran utilidad a la hora de reutilizar la UI, por ejemplo para adaptar la aplicación a tablets. Modificamos el diagrama de actividades para tener en cuenta los fragmentos:

[[image/diagramas/fragments.png]]

Como puede verse, la mayoría de actividades se han transformado en fragmentos, que funcionarán de la misma forma que estaba pensada cuando todavía eran actividades. Sus actividades contenedoras serán las encargadas de gestionar qué fragmentos se muestran en cada momento y en qué disposición.

Podemos ver que ha desaparecido la actividad de editar detalles de partida y que tampoco hay un fragmento en su lugar. Esto es debido a que se ha incluido su funcionalidad en el propio fragmento de detalles.

Aunque se representa un flujo entre fragmentos, es meramente explicativo para entender cómo se iría de una pantalla a otra en móvil, y no significa que haya comunicación directa entre los fragmentos, ya que siempre se hará a través de su actividad contenedora. Por otro lado, cuando hay un fragmento contenido en otro, es porque se muestran los dos a la vez, y esa es su disposición en la pantalla.