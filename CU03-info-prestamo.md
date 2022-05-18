
| Campo| Información|
| -----| ---- |
| Autor | Juan Avila - 15/05/2022 |
| Nombre | Informacion del Usuario |
| Descripción |En este campo el sistema le brindara al usuario toda la informacion correspondiente al credito como, cuantas cuotas debe, cuantas cuotas ya estan pagas, el interes que se le aplica a su credito y su informacion personal digitada en la primer ventana; este campo se podra verificar por medio de la cedula de ciudadania de cada usuario. |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | Tener un perfil creado exitosamente esto para poder buscar cada usuario dependiendo de su CC.|
| Postcondiciones | N/A |
| Mockup|![image](https://user-images.githubusercontent.com/101658121/169166788-95b45127-9643-4434-ba3e-c885238a4d30.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "INFO USUARIO"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar cantidad de meses que se pide el préstamo.|
| | 5. Validar el tipo de interés que se le aplicara.|
| | 6. Generar el mensaje con la cuota a pagar dependiendo los meses. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de aproximar préstamo|
