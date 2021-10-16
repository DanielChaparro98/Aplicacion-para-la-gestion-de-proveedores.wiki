### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Actualizar Producto |
| Descripción | Se actualizara un producto previamente registrado en el sistema  |
| Datos entrada| número, nombre, tipo de producto |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ08 |
| Precondiciones  | Producto previamente registrado en el sistema |
| Postcondiciones | N/A |
| Mockup| ![MockupActualizarProducto](https://user-images.githubusercontent.com/80052130/137064904-39f655ef-54b0-4aa0-a91c-28c55ebe67ad.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digite los campos requeridos |  |
| 2. Hacer click sobre botón "Actualizar"| 3. Validar que los campos requeridos no estén vacíos  |
| | 4. Persistir la información, y devolver mensaje de éxito "Producto actualizado" |
| | 5. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los campos requeridos están vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Campos requeridos vacíos"|
|  | 3.3. Volver al formulario de actualizar producto |