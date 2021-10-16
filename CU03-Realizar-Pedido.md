### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Registrar pedido |
| Descripción | Se registrara un pedido en el sistema |
| Datos entrada| NIT Proveedor , cantidad de productos |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ03 |
| Precondiciones  | Debe estar previamente registrado al menos un proveedor y un producto asociado , en la base de datos |
| Postcondiciones | N/A |
| Mockup| ![MockupSolicitudPedido](https://user-images.githubusercontent.com/80052130/137013715-a068997a-66df-4ccc-a986-5c4f6938bc69.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los campos requeridos para solicitar un pedido |  |
| 2. Hacer click sobre botón "Solicitar"| 3. Validar que los datos no estén vacíos  |
| | 5. Persistir la información, y devolver mensaje de éxito "Su pedido a sido realizado con éxito con numero de pedido #xxxx entregado el dia xxxx-xx-xx" |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los campos requeridos sean vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Campos requeridos incompletos"|
|  | 3.3. Volver al formulario de registrar pedido|