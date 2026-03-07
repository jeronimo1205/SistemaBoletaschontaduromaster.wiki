# Crear evento

## Identificación

| Campo | Información |
|---|---|
| Autor | @jeronimo - 09/03/2026 |
| Nombre | Crear evento |
| Descripción | Permite al organizador registrar un nuevo evento ingresando la información básica necesaria para gestionar la venta de boletas. |
| Datos salida | Evento registrado en el sistema |
| Actor | Organizador / Administrador |
| Requerimiento base | RQ-01 |
| Precondiciones | El usuario debe tener permisos para crear eventos. |
| Postcondiciones | El evento queda almacenado en el sistema y disponible para la venta de boletas. |
| Mockup | Formulario de registro de evento |

---

## Flujo principal

1. El organizador accede al módulo de gestión de eventos.
2. El sistema muestra el formulario para crear un evento.
3. El organizador ingresa el nombre del evento.
4. El organizador ingresa la fecha y hora del evento.
5. El organizador ingresa el lugar y patrocinador.
6. El organizador define las zonas y la cantidad de boletas disponibles.
7. El organizador confirma la creación del evento.
8. El sistema guarda la información del evento.
9. El sistema muestra un mensaje confirmando que el evento fue creado correctamente.

---

## Flujo alternativo

### Datos incompletos
1. El usuario deja campos obligatorios vacíos.
2. El sistema muestra un mensaje indicando que los datos son obligatorios.
3. El sistema solicita completar la información antes de continuar.

---

## Mockup

Formulario de creación de evento

Nombre del evento: [ ]

Fecha: [ ]

Hora: [ ]

Lugar: [ ]

Patrocinador: [ ]

Zona A - Cantidad de boletas: [ ]

Zona B - Cantidad de boletas: [ ]

Zona C - Cantidad de boletas: [ ]

[Crear evento] [Cancelar]