## Requerimientos Funcionales

| Código | Descripción | Rol | Usuario Funcional |
|------|-------------|-----|------------------|
| RQ-01 | Como usuario quiero crear un evento con hora, nombre del evento, fecha, lugar y patrocinador, además del número de boletas y la cantidad de boletas para cada una de las 3 zonas. Zona A: 200 mil, Zona B: 100 mil, Zona C: 50 mil. | Usuario | Organizador |
| RQ-02 | Como usuario quiero comprar boletas para un evento seleccionando el evento, la zona y el número de boletas. Debo registrar nombre, cédula, teléfono y correo. El sistema debe permitir elegir método de pago (tarjeta de crédito, débito o PSE). Se pueden comprar boletas de diferentes zonas pero máximo 10 por compra. | Usuario | Comprador |
| RQ-03 | Como usuario quiero registrar el pago de boletas reservadas ingresando mi número de cédula. Si el usuario existe, se debe registrar el número de comprobante y el valor pagado. Si el valor coincide con el total de las boletas, estas se asignan al comprador. Las boletas se reservan máximo 24 horas. | Usuario | Comprador |
| RQ-04 | Como usuario quiero ver el listado de mis compras realizadas, mostrando nombre del evento, número de boletas, ubicaciones, valor pagado, valor pendiente y estado (reservada, pagada o cancelada). Las compras deben ordenarse por fecha, de la más reciente a la más antigua. | Usuario | Comprador |
| RQ-05 | Como usuario quiero ver la lista de eventos disponibles con fecha del evento, nombre y boletas disponibles por localidad, y desde allí poder reservar boletas para un evento. | Usuario | Comprador |