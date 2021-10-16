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
| Mockup| ![MockupBorrarProveedor](https://user-images.githubusercontent.com/80052130/137043248-2589bd55-a728-4fa2-a000-1ab3a51a4f34.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Diligencie los campos requeridos |  |
| 2. Hacer click sobre botón "Borrar"| 3. Validar que los campos requeridos no estén vacíos |
| | 3. Persistir la información, y devolver mensaje de éxito |
| | 4. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los campos requeridos están vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "campos requeridos vacíos"|
|  | 3.3. Volver a la pantalla de borrar proveedor|