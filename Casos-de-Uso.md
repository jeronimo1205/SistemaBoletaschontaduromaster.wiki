## Casos de Uso

| Código | Nombre corto | Prioridad |
|------|-------------|-----------|
| CU01 | Crear evento | Alta |
| CU02 | Comprar boletas | Alta |
| CU03 | Reportar pago | Alta |
| CU04 | Ver compras | Media |
| CU05 | Ver eventos disponibles | Media |

## CU01 - Crear evento

| Campo | Información |
|------|-------------|
| Identificador | CU01 |
| Nombre | Crear evento |
| Descripción | Como organizador del sistema quiero crear un nuevo evento ingresando nombre del evento, fecha, hora, lugar, patrocinador, número total de boletas y cantidad de boletas por cada zona (A, B y C), para poder poner el evento disponible para la venta de entradas. |

### Criterios de aceptación

- El nombre del evento no debe estar vacío.
- La fecha y hora no deben estar vacías.
- El lugar no debe estar vacío.
- El patrocinador no debe estar vacío.
- El número total de boletas debe ser mayor a 0.
- La cantidad de boletas por zona no debe ser menor a 0.
- La suma de boletas por zona debe ser igual al número total de boletas.
- Los valores de las zonas deben ser:
  - Zona A: $200.000
  - Zona B: $100.000
  - Zona C: $50.000
- El evento debe aparecer en la lista de eventos después de crearlo.