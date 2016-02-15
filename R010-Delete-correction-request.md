|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R010 |
|Nombre caso de uso:| Delete correction request |
|Autor: | Diego Ruiz |
|Actor:| Customer |
|Resumen:| El actor borra una solicitud de corrección en la aplicación |
|Precondición: | El usuario debe estar autenticado en la aplicación, y tener al menos una solicitud de corrección activa |
|Curso básico de eventos:| 1. El usuario selecciona la opción _Correction Request_ del menú principal en la aplicación. |
|                        | 2. EL usuario selecciona la opción _Delete_ para la solicitud a borrar.|
|                        | 3. La solicitud ha sido borrada en la aplicación |
|Postcondición:| La aplicación ha borrado una solicitud de corrección|
|Caminos de excepción: |En el paso 2 cuando el usuario no tiene solicitudes, no podrá realizar la acción.|