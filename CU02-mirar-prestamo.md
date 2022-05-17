

| Campo| Información|
| -----| ---- |
| Autor | Juan Avila - 15/05/2022 |
| Nombre | Aproximar Prestamo |
| Descripción |En esta accion se lograra ver la cuota mes a mes a pagar dependiendo la cantidad de meses, es decir si el usuario decide el credito a 1 meses se mostrara su cuota dependiendo a ese mes, pero si el usuario toma a n meses, se le mostrara el credito a esa cantidad de meses.|
| Datos salida| cantidad de meses credito y cuota mes a mes del credito. |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | Tener un perfil creado en el sistema para poder crear el prestamo.|
| Postcondiciones | N/A |
| Mockup|![image](https://user-images.githubusercontent.com/101658121/164355562-8e1e1d8a-2683-47a0-887c-9050c9bb736e.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "APROXIMAR PRESTAMO"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar cantidad de meses que se pide el préstamo.|
| | 5. Validar el tipo de interés que se le aplicara.|
| | 6. Generar el mensaje con la cuota a pagar dependiendo los meses. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de aproximar préstamo|

