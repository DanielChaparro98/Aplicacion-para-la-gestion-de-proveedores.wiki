### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Registrar proveedor |
| Descripción | Se cancelara el pedido previamente solicitado en el sistema  |
| Datos entrada| Número de pedido, Motivo |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ02|
| Precondiciones  | Un pedido previamente registrado en el sistema en estado de "en proceso".|
| Postcondiciones | Estado de pedido "cancelado" |
| Mockup| ![MockupCancelarPedido](https://user-images.githubusercontent.com/80052130/137016614-292f05c2-7dfa-44d1-8bcf-8d14319af095.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos | 2. Hacer click sobre botón "Cancelar Pedido"| 3. Validar que los datos no estén vacíos  |
| | 3. Validar que las fecha tenga sea un dia después al de hacer la cancelación |
| | 4. Persistir la información, y devolver mensaje de éxito "Cancelación de pedido correcta" |
| | 5. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los campos requeridos son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Campos requeridos vacíos"|
|  | 3.3. Volver al formulario cancelar pedido|