# Full user experience

## Entrenador

Un entrenador entra a la aplicacion. Lo primero que hara sera interactuar con la UI de ejercicios. Para ello, el entrenador va a hacer click en el boton de Ejercicios, hallado en la barra de navegacion en la parte superior de la pantalla.

### Ejercicios
En esta seccion, el entrenador va a tener su glosario de ejercicios, los cuales utilizara mas adelante.

#### Creacion
1. El entrenador hace click en el boton de "Crear nuevo ejercicio".
2. Se abre una ventana en la cual podra ingresar los datos necesarios (nombre, descripcion, multimedia).
3. Cuando hace click en "Crear", la pagina se refresca, y se podra observar el nuevo ejercicio creado.

#### Presentacion
* Cada ejercicio se muestra como un boton con el nombre del mismo.
* Al hacer click en el, se despliega la informacion del ejercicio.
* Dentro de esta seccion desplegada hay dos botones: "Editar" y "Eliminar".

#### Edicion
1. Al hacer click en "Editar", se abre una ventana identica a la de creacion, donde ya tendra cargados los datos del ejercicio.
2. Al hacer click en "Editar" de dicha ventana, la pantalla se refresca y se podran ver los cambios hechos en el ejercicio.

#### Eliminacion
1. Al hacer click en "Eliminar", se abre una ventana de confrimacion.
2. Al hacer click en el boton de "Eliminar" de esta nueva ventana, la pantalla se refresca, y el ejercicio no se vera en la lista.

#### Busqueda
La pantalla tiene una barra de busqueda.
* La busqueda no distingue mayusculas y minusculas, y los resultados son por ejercicios cuyos nombres contengan el texto ingresado.
* Todos los ejercicios cuyos nombres no coincidan con el texto, seran ocultados hasta que esta condicion se cumpla.

#### Restricciones
No se pueden crear dos ejercicios con el mismo nombre.

Una vez creados los ejercicios, el entrenador prosigue a la pantalla de Bloques de Ejercicio (aunque se puede saltear esta parte). Se puede acceder a ella desde la barra de navegacion.

### Bloques de ejercicio
En esta seccion, el entrenador podra definir bloques de ejercicios que van a ser utilizados repetidas veces. Por ejemplo, entradas en calor, ejercicios de fuerza, de estabilidad, etc.

#### Creacion
1. El entrenador hace click en el boton de "Crear nuevo bloque de ejercicio".
2. Se abrira una ventana en la cual podra ingresar nombre y notas del bloque.
3. Debajo se encuentra una tabla, en la cual se iran agregando ejercicios.
4. Hay un boton de "Agregar ejercicio". Al hacer click, se agrega una fila en la tabla que consta de:
* Un dropdown, en el cual podra seleccionar cualquier ejercicio existente.
* Un input, en el cual indicara las repeticiones que corresponden al ejercicio.
* Un boton para eliminar la fila.
5. Se pueden agregar cualquier cantidad de ejercicios.
6. Al hacer click en "Crear", la pantalla se refresca y se podra ver el bloque de ejercicio creado en la lista.

#### Presentacion
* Cada bloque de ejercicio se muestra como un boton con el nombre del bloque de ejercicio.
* Al hacer click, se despliega toda la informacion pertinente del mismo: Las notas y una tabla con los ejercicios/repeticiones.
* Los ejercicios a su vez tienen un link que abrira una ventana con la informacion del mismo.
* Hay dos botones: "Editar" y "Eliminar".

#### Edicion
1. Al hacer click en "Editar", se abre una ventana identica a la de creacion, con los datos del Bloque de ejercicio precargados.
2. Al hacer click en el boton "Editar" de esta nueva ventana, la pantalla se refresca, y los cambios se veran impactados en la UI.

#### Eliminacion
1. Al hacer click en "Eliminar", se abre una ventana pidiendo la confirmacion de la eliminacion.
2. Al hacer click en el boton "Eliminar" de esta, la pantalla se refrescara y el bloque de ejercicio no estara mas en la lista.

#### Busqueda
La pantalla tiene una barra de busqueda.
* La busqueda no distingue mayusculas y minusculas, y los resultados son por Bloques de ejercicios cuyos nombres contengan el texto ingresado.
* Todos los Bloques de ejercicios cuyos nombres no coincidan con el texto, seran ocultados hasta que esta condicion se cumpla.

#### Restricciones
No se pueden crear dos Bloques de ejercicios con el mismo nombre.

Una vez creados los bloques de entrenamiento comunes, el entrenador procede a la pantalla de Rutinas, la cual se halla en la barra de navegacion.

### Rutinas
// TODO("work in progress")

Una vez creadas las rutinas, el ultimo paso en la aplicacion es el de exportarlas. Para ello, accede a la seccion de Exportar Rutinas desde la barra de navegacion.

### Exportar Rutinas
// TODO("work in progress")

Ahora el entrenador puede pasarle este archivo a su cliente para que pueda traerse todo el contenido que le envia.

## Cliente

El cliente recibe este archivo e ingresa en la aplicacion. Lo que tiene que hacer es importar dicho archivo, y lo hara en la seccion de Importar, encontrada en la barra de navegacion.

### Importar Rutinas
// TODO("work in progress")

Esta importacion implica no solo exportar rutinas. Ya vimos todo lo que se necesita para crearlas, asi que este proceso crea:
* Ejercicios
* Bloques de ejercicio
* Rutinas

Cabe destacar que tanto los Bloques de ejercicio como los Ejercicios no pueden tener nombres duplicados, asi que en caso de haber conflictos, estos tendran que ser resueltos para lograr concretar la operacion.

Una vez lograda la importacion, el usuario podra ver todos los ejercicios, bloques de ejercicios y rutinas que su entrenador le compartio.

Adicionalmente, el usuario puede estar interesado en tener un registro de sus ejercicios, por lo cual ira a la pantalla de Seguimientos, ubicada en la barra de navegacion.

### Seguimientos
Los seguimientos son utiles para ver el progreso de uno mismo. En esta seccion se puede llevar un registro de actividades, como cuanto peso levanto haciendo cierto ejercicio, cuantas repeticiones hizo, en cuanto tiempo hizo cierto kilometraje, etc.

#### Creacion
1. El cliente hace click en "Seguir un nuevo ejercicio".
2. Se abrira una ventana la cual tendra un dropdown con los ejercicios que aun no tienen seguimiento.
* El dropdown reconoce los inputs del teclado, por lo cual se puede comenzar a tipear para un rapido acceso al ejercicio.
3. Al hacer click en "Crear", la pantalla se refresca, mostrando el seguimiento en la lista.

#### Presentacion
* Cada seguimiento se muestra como un boton con el nombre del bloque de ejercicio.
* Al hacer click, se despliega una tabla con dos columnas: Fecha y Repeticiones.
* Cada fila representa un registro.
* Hay dos botones: "Agregar seguimiento" y "Eliminar".

#### Agregar seguimiento
1. El cliente hace click en "Agregar seguimiento".
2. Se abrira una ventana la cual tendra un input para ingresar un numero.
3. Al hacer click en "Aceptar", se refrescara la pagina y los cambios se veran impactados.

#### Eliminacion
1. Al hacer click en "Eliminar", se abre una ventana pidiendo la confirmacion de la eliminacion.
2. Al hacer click en el boton "Eliminar" de esta, la pantalla se refrescara y el seguimiento no estara mas en la lista.

#### Busqueda
La pantalla tiene una barra de busqueda.
* La busqueda no distingue mayusculas y minusculas, y los resultados son por Seguimientos cuyos nombres contengan el texto ingresado.
* Todos los Seguimientos cuyos nombres no contengan el texto, seran ocultados hasta que esta condicion se cumpla.

#### Restricciones
Como fue mencionado en la creacion, no pueden haber dos seguimientos para un mismo ejercicio.


![Use cases](https://github.com/guidomarchini/remotetrainer/blob/dev/gitfiles/Use%20Cases.jpg?raw=true)