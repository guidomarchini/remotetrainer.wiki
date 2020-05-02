El proyecto esta separado en capas. Yendo desde mas abajo:

## Persistence
Ubicada en el package unq.edu.remotetrainer.persistence, contiene dos tipos de clases:
* Entities: Son las entidades que se guardan en la base de datos. Contiene toda la informacion pertinente a las tablas que se guardan. Todas las clases tienen como sufijo "Entity" (ej: ExerciseEntity).
* Repository: Son los unicos que tienen visibilidad a la base de datos. Todas las clases tienen como sufijo "Repository" (ej: ExerciseRepository).

## Model
Ubicada en el package unq.edu.remotetriainer.model, contiene clases del modelo de la aplicacion. Todas estas clases son POJO, por lo cual este package esta libre de logica de cualquier tipo.

## Mappers
No es una capa en si, pero voy a hacer una breve mencion de este package ubicado en unq.edu.remotetrainer.mapper. Estas clases conocen la relacion entre los objetos del Modelo y los de Persistencia, por lo cual se encargan de la conversion de los mismos.
Tienen como sufijo "Mapper". Por ejemplo: el ExerciseMapper se sabe convertir un Exercise (Modelo) en un ExerciseEntity (Persistence), y viceversa.
Esto se utiliza para no ensuciar el dominio.

## Application
En esta capa podemos encontrar los controllers y los servicios.

### Controllers
En este proyecto hay dos tipos de controllers:
* REST Controllers (package unq.edu.remotetrainer.application.rest), en donde se define la API rest del CRUD. Estos controllers cuentan de un validator, que validaran que el Request recibido este bien formado.
* UI Controllers (package unq.edu.remotetrainer.application.ui), en donde se define la API web-friendly. Este controller es mucho mas sencillo que el REST, ya que solo soporta metodos get.

Ambos Controllers utilizan los services para las operaciones de CRUD sobre los objetos de dominio.

### Services
En el package unq.edu.remotetrainer.application.service se encuentran los servicios necesarios para operar sobre los objetos de dominio. Estos servicios conocen a los repositorios, y utilizan los mappers para transformar los objetos que recibe el Controller para que lo procese un Repository.

Por otro lado, tenemos la carpeta de resources, en donde podemos identificar dos sub-carpetas principales:
### Templates
Dentro de esta carpeta se encuentran los templates de cada pagina. Estos templates son los que devuelve el UI Controller, utilizando mustache para rellenar los valores iniciales.
Tambien se puede ver una carpeta commons, en donde se agregan los componentes comunes a todas las paginas (ej common-libraries).

### Static
Contenido estatico del proyecto. Aca se puede encontrar lo que se necesite agregar en HTML como css y js.

Por ultimo tenemos las clases necesarias para que Spring funcione. Estas son:
* RemoteTrainerApplication: Con esto levanta la App en localhost.
* RemoteTrainerConfiguration: La podemos utilizar para ejecutar cualquier cosa una vez levantada la aplicacion (ejemplo, crear datos en la base de datos)
* RemoteTrainerAdvice: Se encarga del mapeo de excepciones a status codes.

## Estructura del proyecto
![project](https://github.com/guidomarchini/remotetrainer/blob/dev/gitfiles/project-structure.png?raw=true)

## Arquitectura
![architecture](https://github.com/guidomarchini/remotetrainer/blob/dev/gitfiles/architecture.jpeg?raw=true)


## Ejemplo de flujo
![flowchart](https://github.com/guidomarchini/remotetrainer/blob/dev/gitfiles/flowchart.jpeg?raw=true)

Explicacion:
Este es el caso de cualquier GET a la aplicacion.
El usuario entra desde su browser a alguna pagina del dominio. Spring va a escuchar este Request y va a delegarlo al Controller que encuentre para ese Request.
El Controller va a delegar la funcionalidad a un Service.
El Service va a llamar al Repository, pidiendo el o los objetos que hayan pedido desde el browser.
El Repository va a comunicarse con la base de datos, y va a devolver las Entities encontradas.
De vuelta en el Service, este llama al Mapper para convertir las Entities en Model. Luego, se devuelven al Controller.
El Controller devuelve esos objetos, y Spring se encarga de renderizarlos.