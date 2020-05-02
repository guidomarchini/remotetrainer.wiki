Para la primer entrega hay mejoras en la UI:
* Mejor alineacion, espacio, etc.
* Agregado un toast que muestra el mensaje de error del backend, en caso de haber uno.
* Agregada la funcionalidad de busqueda de ejercicios.

Por otro lado, se agrega el soporte de MySQL (antes habia un H2).

Casos de uso agregados:
* El usuario intenta crear un nuevo seguimiento, ingresando un numero invalido. La modal se cierra, y se abre un toast abajo con la descripcion del error (*).
* Se tienen dos ejercicios: "Flexiones pecho" y "Flexiones triceps". El usuario comienza a escribir "flexiones ", hasta ahora ningun cambio. Cuando agrega la t (quedando "flexiones t"), el ejercicio de "Flexiones pecho" desaparece de la UI, quedando solo "Flexiones triceps".
* Utilizando el ejemplo anterior, el usuario ingresa "pecho" en la barra de busqueda. Esto oculta "Flexiones triceps".


(*) Esto es el caso de uso actual. Luego se tendran que agregar validaciones del lado de la UI para que se respete el contrato de la API.