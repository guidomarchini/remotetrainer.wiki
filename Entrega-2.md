###  Cambios en el Front-End 
* Agregada la seccion de Bloques de Ejercicio.
* Agregada la barra de busqueda en trackings.
* Eliminado el favorito de trackings.
* Agregado un tooltip en todas las paginas con una breve explicacion de la seccion.

### Cambios en el Back-End
* Abstraccion de Mappers.
* Abstraccion de comportamiento CRUD de Services. Ahora solo hay que definir los metodos personalizados de cada servicio.
* Arreglada la relacion entre ExerciseBlock y ExerciseRepetition.
* Validaciones del lado del controller que devuelven HttpStatus.BAD_REQUEST.
* Agregado logging.

Se Hizo un fuerte trabajo sobre los tests.
* Abstraccion de RepositoryTests. Ahora solo se tienen que definir metodos personalizados.
* Abstraccion de ServiceTests. Ahora solo se tienen que definir metodos personalizados.
* Agregados tests de UI para las paginas de Home y de Exercises.
* Agregados tests de integracion usando RestAssured.

Covertura de tests:
![coverage](https://github.com/guidomarchini/remotetrainer/blob/dev/gitfiles/delivery2/test%20coverage.png?raw=true)

Los valores bajos representan:
* Excepciones.
* Modelos aun no trabajados.
* Entidades aun no trabajadas.