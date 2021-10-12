### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Registrar proveedor |
| Descripción | Se registrara un proveedor , diligenciando cada campo del formulario correspondiente. |
| Datos entrada| NIT , nombre ,teléfono, producto |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | El usuario debe ingresar todos los datos requeridos en el formulario del proveedor |
| Postcondiciones | Se agrega en la base de datos el registro del proveedor con todos los campos diligenciados |
| Mockup| ![MockupActualizarProveedor](https://user-images.githubusercontent.com/80052130/137041260-c36234dc-66c5-4f7c-bcd2-ffb5055439bc.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita todos los campos requeridos en el formulario |  |
| 2. Hacer click sobre botón "Registrar"| 3. Validar que los datos obligatorios no estén vacíos  |
| | 4. Persistir la información , devolviendo un mensaje "El proveedor fue registrado" |
| | 5. Mostrar en la pantalla el mensaje de éxito en el registro de un proveedor |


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