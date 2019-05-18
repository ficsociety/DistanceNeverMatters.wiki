# Backend

La función principal de nuestro backend  es la de permitir la comunicación con nuestra base de datos y persistir los datos en ella. Se trata de una aplicación basada en [Spring Boot](https://spring.io/projects/spring-boot) que al igual que nuestra base de datos,  está desplegada en Google Cloud Platform. Nos proporciona una API Rest que es usada por nuestra aplicación Android. 

## Endpoints

### Crear partida

 - **Tipo de petición:**  POST
 - **URL:** https://distance-never-matters-backend.appspot.com/games
 - **Header:** email
 - **Body:** gameDto
   * Nombre
   * Descripción
   * Identificador del mapa
   * Asociación entre marcadores y modelos usados por el master   
 - **Resultado:** Código de partida 

### Buscar partida por código
 - **Tipo de petición:**  GET
 - **URL:** https://distance-never-matters-backend.appspot.com/game/{codigo}
 - **Resultado:** gameDetailDto
   * Nombre
   * Descripción
   * Fecha
   * Estado
   * Código
   * Master
   * Jugadores en la partida
   
### Buscar partidas del master
 - **Tipo de petición:** GET
 - **URL:** https://distance-never-matters-backend.appspot.com/user/master/games
 - **Header:** Email
 - **Resultado:** Lista de gameDetailDto
   * Nombre
   * Descripción
   * Fecha
   * Estado
   * Código
   * Master
   * Jugadores en la partida

### Buscar partidas de un jugador
 - **Tipo de petición:** GET
 - **URL:** https://distance-never-matters-backend.appspot.com/user/games
 - **Header:** Email
 - **Resultado:** Lista de gameDetailDto
   * Nombre
   * Descripción
   * Fecha
   * Estado
   * Código
   * Master
   * Jugadores en la partida

### Buscar todas las partidas de un usuario
 - **Tipo de petición:** GET
 - **URL:** https://distance-never-matters-backend.appspot.com/games
 - **Header:** Email
 - **Resultado:** Lista de gameDetailDto
   * Nombre
   * Descripción
   * Fecha
   * Estado
   * Código
   * Master
   * Jugadores en la partida

### Entrar en una partida
 - **Tipo de petición:** POST
 - **URL:** https://distance-never-matters-backend.appspot.com/game/join
 - **Header:** Email
 - **Body:**  joinGameDto
   * Identificador del marcador
   * Identificador del modelo
   * Código de partida

### Salir de una partida
 - **Tipo de petición:** DELETE
 - **URL:**https://distance-never-matters-backend.appspot.com/game/leave/{código}
 - **Header:** Email

### Cambiar estado de una partida
 - **Tipo de petición:** POST
 - **URL:** https://distance-never-matters-backend.appspot.com/game/state
 - **Body:** updateStateDto
   * Código de partida
   * Estado

### Recuperar mapas
 - **Tipo de petición:** GET
 - **URL:** https://distance-never-matters-backend.appspot.com/maps
 - **Resultado:** Lista de mapas
   * Nombre 
   * URL
   * Identificador

### Recuperar marcadores
 - **Tipo de petición:** GET
 - **URL:** https://distance-never-matters-backend.appspot.com/markers
 - **Resultado:** Lista de marcadores
   * Nombre 
   * URL
   * Identificador

### Recuperar modelos
 - **Tipo de petición:** GET
 - **URL:** https://distance-never-matters-backend.appspot.com/models
 - **Resultado:** Lista de modelos
   * Nombre 
   * URL
   * URL de la preview
   * Identificador


### Eliminar partida
 - **Tipo de petición:** DELETE
 - **URL:** https://distance-never-matters-backend.appspot.com/game/{código}
 
 
### Actualizar partida

 - **Descripción:** Permite modificar el nombre, descripción, estado y eliminar jugadores de una partida. No se permite cambiar el mapa.
 - **Tipo de petición:** POST
 - **URL:** https://distance-never-matters-backend.appspot.com/game
 - **Body** : gameDetailsDto