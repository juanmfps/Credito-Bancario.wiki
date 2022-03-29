### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Avila - 28/03/2022 |
| Nombre | Crear Prestamo |
| Descripción | Crear un prestamo con los datos, numero de identificacion, nombre completo y dinero a prestar; con las diferentes cuotas a pagar dependiendo de la tasa de interes(1.5 <= 06 meses, 2.5 a 12 meses, 3.5 a 24 meses, y 4.5 mas de 24 meses)|
| Datos entrada| numero de identificación, nombre completo, dinero a prestar, cantidad de meses del prestamo |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | CB01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![image](https://user-images.githubusercontent.com/101658121/160643799-56587521-ede1-4359-b7a4-c5af9d501e69.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "CREAR PRESTAMO"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar cantidad de meses que se pide el préstamo.|
| | 5. Validar el tipo de interés que se le aplicara.|
| | 6. Generar el mensaje de creación del préstamo. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear préstamo|

—----------------------------- - *-- - - - - - 
