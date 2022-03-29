### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Avila - 28/03/2022 |
| Nombre | Crear Prestamo |
| Descripción | Crear un prestamo con los datos, numero de identificacion, nombre completo y dinero a prestar; con las diferentes cuotas a pagar dependiendo de la tasa de interes(1.5 <= 06 meses, 2.5 a 12 meses, 3.5 a 24 meses, y 4.5 mas de 24 meses)|
| Datos entrada| numero de identificación, nombre completo y dinero a prestar |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | CB01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad del paciente|
| | 7. Generar el mensaje de creación de la cita. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|

—----------------------------- - *-- - - - - - 
