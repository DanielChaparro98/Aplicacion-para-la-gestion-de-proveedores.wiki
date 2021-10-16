### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Actualizar un proveedor |
| Descripción | Se actualiza un proveedor previamente registrado |
| Datos entrada| nombre, teléfono, producto |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ06|
| Precondiciones  | El proveedor debe ya estar registrado en la base de datos |
| Postcondiciones | N/A |
| Mockup| ![MockupActualizarProveedor](https://user-images.githubusercontent.com/80052130/137041260-c36234dc-66c5-4f7c-bcd2-ffb5055439bc.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Diligencie los campos requeridos |  |
| 2. Hacer click sobre botón "Actualizar proveedor"| 3. Validar que los campos requeridos no estén vacíos  |
| | 5. Persistir la información, y devolver mensaje de éxito "Proveedor Actualizado" |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los campos requeridos no estén vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "campos requeridos vacíos"|
|  | 3.3. Volver al formulario de actualizar proveedor |