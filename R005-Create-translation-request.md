|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R005 |
|Nombre caso de uso:| Create translation request |
|Autor: | Diego Ruiz |
|Actor:| Customer |
|Resumen:| El actor crea una solicitud de traducción en la aplicación |
|Precondición: | El usuario debe estar autenticado en la aplicación |
|Curso básico de eventos:| 1. El usuario selecciona la opción _Translation Request_ del menú principal en la aplicación. |
|                        | 2. EL usuario selecciona la opción _Create_, la aplicación despliega el formulario con los campos necesarios para la solicitud. |
|                        | 3. El usuario digita la información y guarda la solicitud. |
|                        | 4. La solicitud ha sido creada en la aplicación |
|Postcondición:| La aplicación ha creado una solicitud de traducción|
|Caminos de excepción: |En el paso 3 cuando la información no esta completa la aplicación le informa al usuario para que intente nuevamente.|