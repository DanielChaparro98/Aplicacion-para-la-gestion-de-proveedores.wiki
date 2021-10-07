### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Registrar proveedor |
| Descripción | Se registrara un proveedor , diligenciando cada campo del formulario correspondiente. |
| Datos entrada| NIT , nombre ,teléfono |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | El usuario debe ingresar todos los datos requeridos en el formulario del proveedor |
| Postcondiciones | Se agrega en la base de datos el registro del proveedor con todos los campos diligenciados |
| Mockup| A traves del menú se accederá al apartado registro de proveedor  ![MockupRegistroProveedor](https://user-images.githubusercontent.com/80052130/136117371-b713caf6-f9cf-4b7c-b1ae-731a34916552.PNG)|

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