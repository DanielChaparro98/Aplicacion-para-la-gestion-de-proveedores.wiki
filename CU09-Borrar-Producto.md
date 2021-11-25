### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Borrar Producto |
| Descripción | Se borrara un producto previamente registrado en el sistema  |
| Datos entrada| número |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ09 |
| Precondiciones  | Producto previamente registrado en el sistema |
| Postcondiciones | N/A |
| Mockup| ![eliminarProveedor](https://user-images.githubusercontent.com/80052130/143382212-023f26f8-7118-41ad-a9ea-667d3de7ec1f.PNG)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Seleccionar el registro en la tabla   |
| 2. Hacer click sobre botón "Borrar"| 3. Validar que los campos requeridos no estén vacíos  |
| | 5. Persistir la información, y devolver mensaje de éxito "Producto borrado"|
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Exista una selección en la tabla  | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Campos requeridos vacíos"|
|  | 3.3. Volver a la pantalla de borrar producto|