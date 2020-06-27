# Casos de uso
## Exportar
Se agrego una pagina para exportar el contenido de la aplicacion, generando un archivo para que otra persona se lo pueda copiar (ver Importacion de contenido).

### Exportando el contenido
El usuario entra en la pagina de Exportar. Esta contiene tres secciones distintas:
* Ejercicios
* Bloques de ejercicio
* Rutinas

Al hacer click en una seccion, se despliega todo el contenido que el usuario tenga en dicha seccion.

* El usuario hace click en "Ejercicios". Se despliegan todos los ejercicios que el usuario tiene creado, junto a una barra de busqueda similar a la de la pagina "Ejercicios".
* El usuario hace click en "Bloques de ejercicio". Se despliegan todos los bloques de ejercicio nombrados, junto a una barra de busqueda similar a la de la pagina "Bloques".
* El usuario hace click en "Rutinas". Se despliegan todas las rutinas, ordenadas por fecha en orden descendente.

Cada contenido esta precedido por un checkbox. Al hacer click tanto en el mismo como en el nombre del contenido, el checkbox se tilda/destilda.

Al hacer click en el boton "Exportar contenido", se descarga un archivo "Remote Trainer - export.txt" (nombre a ser personalizado).

## Importacion
Se agrego una pagina para importar contenido generado por el punto anterior.

### Importando contenido
El usuario entra en la pagina de Importacion. Esta contiene un input, con el cual el usuario puede seleccionar un archivo generado en el punto anterior.

Hace click en "Importar". Un toast aparece en la parte inferior derecha, mostrando el mensaje "Datos importados".

Todo el contenido seleccionado en el punto anterior puede encontrarse ahora en la aplicacion, teniendo en cuenta lo siguiente:

* Los ejercicios cuyo nombre es igual a otro ejercicio existinte son ignorados.
* Los bloques de ejercicio cuyo nombre es igual a otro bloque de ejercicio existente son ignorados.