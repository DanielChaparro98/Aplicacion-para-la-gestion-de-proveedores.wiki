### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Registrar proveedor |
| Descripción | Se aplazara un pedido en el sistema |
| Datos entrada| número de pedido, motivo |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ05|
| Precondiciones  | Pedido previamente solicitado y registrado en el sistema |
| Postcondiciones | N/A |
| Mockup| ![MockupAplazarPedido](https://user-images.githubusercontent.com/80052130/137599083-0e0efda5-36bd-4a9b-8f22-a140dee1078f.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Llene todos los campos requeridos |  |
| 2. Hacer click sobre botón "Aplazar pedido"| 3. Validar que los campos no estén vacíos  |
| | 4. Validar que las fechas sean mayores a hoy|
| | 5. Validar que la fecha de entrega sea un dia anterior al de la fecha en la que se va ha hacer el aplazamiento 
| | 6. Persistir la información, y devolver mensaje de éxito "Pedido Aplazado con nueva fecha de entrega xxxx-xx-xx" |
| | 7. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los campos requeridos están vacíos | 3.1. No almaceno |
|  | 3.2. Mensaje en pantalla "Campos requeridos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|