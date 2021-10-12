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
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![MockupActualizarProveedor](https://user-images.githubusercontent.com/80052130/137041260-c36234dc-66c5-4f7c-bcd2-ffb5055439bc.PNG)|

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