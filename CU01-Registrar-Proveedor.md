### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Registrar proveedor |
| Descripción | Se registrara un   |
| Datos entrada| NIT , nombre ,teléfono |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | El usuario debe ingresar todos los datos requeridos en el formulario del proveedor |
| Postcondiciones | Se agrega en la base de datos el registro del proveedor con todos los campos diligenciados |
| Mockup| Se llega haciendo click en el botón registrar viaje. ![Demo (1)](https://user-images.githubusercontent.com/54365595/115477272-32770b80-a209-11eb-8186-ea46ac5a2655.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que las fechas sean mayores a hoy|
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|