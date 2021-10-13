### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Visualizar pedidos |
| Descripción | Se visualizara una lista de pedidos en curso, aplazados, cancelados y realizados   |
| Datos entrada| N/A |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ02|
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| ![MockupListaPedidos](https://user-images.githubusercontent.com/80052130/137069215-1d2a21af-7319-4e6d-aaa7-a0714c1f1d7d.PNG)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que las fechas sean mayores a hoy|
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|