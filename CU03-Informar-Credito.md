
| Campo| Información|
| -----| ---- |
| Autor | Juan Avila - 15/05/2022 |
| Nombre | Informar Credito|
| Descripción |En esta accion el sistema le brindara al usuario toda la informacion correspondiente al credito como, cuantas cuotas debe, cuantas cuotas ya estan pagas, el interes que se le aplica a su credito y su informacion personal digitada en la primer ventana; este campo se podra verificar por medio de la cedula de ciudadania de cada usuario. |
| Actor | Valentina Neira |
| Requerimiento  base  | RQ01|
| Precondiciones  | Tener un perfil creado exitosamente, esto para poder buscar cada usuario dependiendo de su CC.|
| Postcondiciones | N/A |
| Mockup|![image](https://user-images.githubusercontent.com/101658121/169167488-d98f4107-6147-49b5-bcb5-2d3340a16641.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Verificar el dato de entrada "Cedula de Ciudadania" |  |
| 2. Hacer click sobre botón "INFO USUARIO"| 3. Validar que los datos no estén vacíos  |
| | 4. Dar la informacion al usuario encontrada en el sistema.|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de Informar Credito.|
