### Registrar proveedor
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | DanielChaparro98 - 30/09/2021 |
| Nombre | Registrar proveedor |
| Descripción | Se registrara un   |
| Datos entrada| correo del docente, clave |
| Datos salida| N/A |
| Actor | docente|
| Requerimiento  base  | RQ02|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![MockupBorrarProveedor](https://user-images.githubusercontent.com/80052130/137043248-2589bd55-a728-4fa2-a000-1ab3a51a4f34.PNG)|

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