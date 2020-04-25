Se demostrara la siguiente funcionalidad:

## CRUD de ejercicios
Se tendra una pagina inicial con algunos ejercicios cargados por default.
Se pueden crear, modificar y borrar ejercicios.

## Creacion de seguimientos
Se podran crear seguimientos de ejercicios desde la UI.

## Casos de uso
### Seccion de ejercicios
El usuario ingresa a la aplicacion para ver sus ejercicios.
Al comienzo, el usuario nada mas podra ver el nombre de los mismos. Si hace click, se desplegara la descripcion y link del mismo, junto con los botones de editar y eliminar.

Habra un boton de creacion de ejercicio. Al hacer click, va a aparecer un modal en el cual se podra completar el nombre, descripcion y link. Al hacer click en crear, el nuevo ejercicio va a aparecer en la pantalla.

Al hacer click en el boton editar de un ejercicio, se abrira un modal similar al de creacion, con los datos del ejercicio ya cargados. Al hacer click en editar, los cambios se veran reflejados en la pantalla.

Al hacer click en el boton eliminar de un ejercicio, se abrira una ventana de confirmacion. Tras dar el OK, el ejercicio no se vera en la lista.

### Seccion de seguimientos
El usuario ingresa a la seccion de seguimientos. Originalmente no va a poder ver ningun seguimiento.
Al apretar el boton de crear nuevo seguimiento, se abre un modal en donde el usuario puede elegir el ejercicio que quiere seguir. Apareceran todos los ejercicios creados. Una vez creado el seguimiento, la pantalla se refresca, mostrando el ejercicio.
Al hacer click de nuevo en el boton crear, el ejercicio al cual se lo esta siguiendo no aparece mas.
Al hacer click en el nombre del ejercicio seguido, se despliega una seccion con dos botones, en donde el usuario va a poder agregar un seguimiento (el favorito esta WIP). Al hacer click en agregar seguimiento, se despliega un modal preguntando la cantidad que se hizo. Al aceptar, se refresca la pantalla y se puede ver, si se despliega, el nuevo seguimiento.

Se crea un ejercicio nuevo, y se vuelve a la seccion de seguimientos. El nuevo ejercicio aparecera elegible dentro de las opciones.