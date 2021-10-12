### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Registrar producto |
| Descripción | Se registrara un producto en el sistema   |
| Datos entrada| Número de producto, nombre , tipo |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ02|
| Precondiciones  | Ingresar la información solicitada en cada de uno de los campos requeridos |
| Postcondiciones | Registro de un producto en el sistema |
| Mockup| ![MockupRegistroProducto](https://user-images.githubusercontent.com/80052130/137009225-ee498790-a081-4b1e-9927-a087a0a4df97.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos de los campos requeridos |  |
| 2. Hacer click sobre botón "Registrar"| 3. Validar que los campos requeridos no estén vacíos  |
| | 4. Persistir la información, y devolver mensaje de éxito |
| | 5. Mostrar en pantalla el mensaje de éxito "Producto registrado en el sistema" |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los campos requeridos están vacíos | 1.1. No almaceno el proveedor  |
|  | 1.2. Mensaje en pantalla "Completar campos requeridos"|
|  | 1.3. Volver al formulario de registro de proveedor|
| 2. El campo NIT recibe caracteres numéricos, o mayores a 9 dígitos | 2.1. No almaceno proveedor |
|  | 2.2. Mensaje en pantalla "Solo se aceptan caracteres numéricos , o NIT mayor al tamaño establecido(9)|
|  | 2.3. Volver al formulario de registro de proveedor|
| 3. El campo Teléfono recibe caracteres numéricos | 3.1 No almaceno proveedor |
|  | 3.1. Mensaje en pantalla "Solo se aceptan caracteres numéricos o Teléfono mayor al tamaño establecido(9)|
|  | 3.2 Volver al formulario de registro de proveedor|