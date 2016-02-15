|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R012 |
|Nombre caso de uso:| Delete language |
|Autor: | Diego Ruiz |
|Actor:| Translator |
|Resumen:| El actor borra un idioma de su perfil de la aplicación |
|Precondición: | El usuario debe estar autenticado en la aplicación, tener el rol de traductor, y tener al menos un idioma asociado a su perfil |
|Curso básico de eventos:| 1. El usuario selecciona la opción _Skills_ del menú principal en la aplicación. |
|                        | 2. EL usuario selecciona la opción _Delete_ sobre el idioma a borrar|
|                        | 3. La aplicación borra el idioma del traductor|
|Postcondición:| La aplicación ha borrado el idioma al traductor|
|Caminos de excepción: |En el paso 1 seleccionar otro menú, no tener idiomas creados.|