# Almacenamiento

En este apartado detallaremos las distintas formas de almacenamiento de DNM:

## Caching
En nuestra aplicación haremos caching de tres recursos: mapas, marcadores y la preview de los modelos. Para realizar esta labor, tras analizar varias alternativas para esto, hemos optado por usar la librería [Glide](https://bumptech.github.io/glide/) porque desde nuestro punto de vista es la más cómoda y eficiente. Glide comprueba varias capas de cachés antes de iniciar una nueva solicitud de una imagen, lo hace de la siguiente manera:

 - Comprueban si el recurso está en la memoria y, si es así, devuelven la imagen inmediatamente. Esto suele ocurrir en dos casos:
   * La imagen se está mostrando en otra vista en este momento.
   * La imagen se cargó recientemente y aún no está en memoria.
  
 - Comprueba si la imagen está en el disco y si es así, la recupera rápidamente de forma asíncrona. Ocurre en dos casos:
   * La imagen se ha decodificado, transformado y escrito en la caché del disco anteriormente,
   * Los datos de los que se obtuvo esta imagen se escribieron antes en la caché del disco.
- Si ninguno de los dos métodos funcionó, Glide obtendrá la imagen a partir del origen, en nuestro caso de trata de un url.

## Cola en memoria
Se ha decidido mantener un histórico de tiradas de dados de los jugadores. Dicho histórico servirá para permitir al usuario recordar cuáles fueron las últimas X tiradas realizadas. Se implementará mediante una cola en memoria, y el histórico de datos solo estará disponible durante el tiempo de vida de la aplicación, puesto que dichos datos no serán guardados de manera persistente en la aplicación.

## Base de datos
En este caso se trata de la base de datos que usará nuestro Backend, para esta, dispondremos de una instancia de MySQL 5.7 en Google Cloud Platform. Se ha configurado con 1 CPU y 10 GB de almacenamiento. 

## Almacenamiento externo 
El almacenamiento externo se utilizará para el caso en el que se descargue algún marcador para utilizar en las partidas reales. Dentro de la carpeta _Pictures_ se creará otra llamada _Marcadores_ en la que se almacenará los marcadores descargados para poder imprimirlos posteriormente. 

Adicionalmente, para acceder al área de almacenamiento externo es necesario obtener el permiso correspondiente  para acceso de lectura y escritura. 

## Shared preferences
Las preferencias compartidas se usarán en un primer momento para almacenar el idioma de la aplicación y el nombre del usuario. También se emplearán para almacenar si el usuario a aceptado el acuerdo de usuario de la aplicación. Se espera que en futuras versiones se almacene también la configuración de cada usuario para la aplicación, como por ejemplo en el uso de las notificaciones.


## Global Vars
Se ha creado una clase Global Vars que se utiliza para el acceso a variables que son necesarias en varias actividades a la vez. Para ello se ha creado un Singleton para que haya una única instancia y se acceda a través de él a los campos requeridos.