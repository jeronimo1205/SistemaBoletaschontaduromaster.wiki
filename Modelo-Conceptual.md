
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/80898709-c885-4abf-8da3-07ef494ed76a" />


| Concepto | Descripción | Observaciones |
|---------|-------------|--------------|
| Evento | Representa un espectáculo programado con nombre, fecha, hora, lugar y patrocinador. | Cada evento debe tener tres zonas: A, B y C. |
| Zona | Representa una localidad dentro del evento donde se distribuyen las boletas. | Zona A: 200.000 – Zona B: 100.000 – Zona C: 50.000. |
| Boleta | Representa el derecho de ingreso a un evento en una zona específica. | Puede estar disponible, reservada o pagada. |
| Comprador | Representa la persona que adquiere boletas. | Se identifica por número de cédula. |
| Compra | Representa el registro de una adquisición de una o varias boletas. | Máximo 10 boletas por compra. Se cancela si no se paga en 24 horas. |
| Pago | Representa el registro del pago realizado para confirmar una compra. | Solo se permite un pago por compra y debe coincidir exactamente con el valor total. |
| Evento–Zona | Relaciona un evento con sus zonas disponibles. | Relación uno a muchos (1:N). |
| Zona–Boleta | Relaciona cada zona con las boletas que contiene. | La cantidad depende de la capacidad definida. |
| Comprador–Compra | Relaciona al comprador con las compras realizadas. | Un comprador puede tener varias compras. |
| Compra–Pago | Relaciona la compra con su respectivo pago. | Si no hay pago en 24 horas, la compra se cancela y las boletas se liberan. |
