### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Borrar proveedor |
| Descripción | Se borrara un proveedor previamente registrado en la aplicación |
| Datos entrada| NIT |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ07 |
| Precondiciones  | Proveedor previamente registrado en la aplicación |
| Postcondiciones | N/A |
| Mockup| ![MockupBorrarProveedor](![eliminarProveedor](https://user-images.githubusercontent.com/80052130/143381104-ec277221-43f4-4de6-abb9-814f1cd0298f.PNG)
)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Seleccione la el registro en la tabla de proveedores |  |
| 2. Hacer click sobre botón "Borrar"| 3. Validar que los campos requeridos no estén vacíos |
| | 3. Persistir la información, y devolver mensaje de éxito |
| | 4. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Campo en la tabla registrado | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "campos requeridos vacíos"|
|  | 3.3. Volver a la pantalla de borrar proveedor|