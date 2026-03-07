# F02 Casos de uso

| Código | Nombre corto | Prioridad |
|---|---|---|
| [CU01](CU01) | Crear evento | Alta |
| [CU02](CU02) | Registrar cliente | Alta |
| [CU03](CU03) | Ver eventos disponibles | Alta |
| [CU04](CU04) | Comprar boletas | Alta |
| [CU05](CU05) | Reportar pago | Media |
| [CU06](CU06) | Ver historial de compras | Media |

---

# CU01 Crear evento

| Campo | Descripción |
|---|---|
| Código | CU01 |
| Nombre | Crear evento |
| Actor | Administrador / Organizador |
| Descripción | Permite crear un evento ingresando los datos necesarios para la venta de boletas. |
| Precondición | El administrador debe estar autorizado para crear eventos. |
| Postcondición | El evento queda registrado en el sistema y disponible para la venta de boletas. |

### Flujo principal
1. El usuario ingresa al módulo de eventos.
2. El sistema muestra el formulario de creación de evento.
3. El usuario ingresa nombre, fecha, hora, lugar y patrocinador.
4. El usuario define las zonas y cantidad de boletas.
5. El sistema guarda la información del evento.
6. El sistema confirma la creación del evento.

---

# CU02 Registrar cliente

| Campo | Descripción |
|---|---|
| Código | CU02 |
| Nombre | Registrar cliente |
| Actor | Administrador |
| Descripción | Permite registrar un cliente en el sistema para poder realizar compras de boletas. |
| Precondición | El cliente no debe estar registrado previamente. |
| Postcondición | El cliente queda almacenado en la base de datos. |

### Flujo principal
1. El usuario accede al módulo de registro de clientes.
2. El sistema muestra el formulario de registro.
3. El usuario ingresa nombre, identificación, teléfono y correo.
4. El sistema valida los datos ingresados.
5. El sistema guarda la información del cliente.
6. El sistema confirma el registro del cliente.

---

# CU03 Ver eventos disponibles

| Campo | Descripción |
|---|---|
| Código | CU03 |
| Nombre | Ver eventos disponibles |
| Actor | Comprador |
| Descripción | Permite visualizar la lista de eventos disponibles para comprar boletas. |
| Precondición | Debe existir al menos un evento registrado. |
| Postcondición | El usuario puede seleccionar un evento para comprar boletas. |

### Flujo principal
1. El usuario accede al listado de eventos.
2. El sistema muestra los eventos disponibles.
3. El usuario selecciona un evento.
4. El sistema muestra la información del evento y las zonas disponibles.

---

# CU04 Comprar boletas

| Campo | Descripción |
|---|---|
| Código | CU04 |
| Nombre | Comprar boletas |
| Actor | Comprador |
| Descripción | Permite comprar boletas para un evento seleccionando zona y cantidad. |
| Precondición | El evento debe tener boletas disponibles. |
| Postcondición | Las boletas quedan reservadas para el comprador. |

### Flujo principal
1. El usuario selecciona un evento.
2. El sistema muestra las zonas disponibles.
3. El usuario selecciona la zona.
4. El usuario ingresa la cantidad de boletas.
5. El sistema calcula el valor total.
6. El sistema registra la compra como reservada.

---

# CU05 Reportar pago

| Campo | Descripción |
|---|---|
| Código | CU05 |
| Nombre | Reportar pago |
| Actor | Comprador |
| Descripción | Permite registrar el pago de una compra de boletas. |
| Precondición | Debe existir una compra reservada. |
| Postcondición | La compra queda confirmada y las boletas pasan a estado pagado. |

### Flujo principal
1. El usuario accede al módulo de pagos.
2. El usuario ingresa el número de comprobante.
3. El usuario selecciona el método de pago.
4. El sistema valida la información.
5. El sistema registra el pago.
6. El sistema actualiza el estado de las boletas.

---

# CU06 Ver historial de compras

| Campo | Descripción |
|---|---|
| Código | CU06 |
| Nombre | Ver historial de compras |
| Actor | Comprador |
| Descripción | Permite visualizar las compras realizadas por el cliente. |
| Precondición | El cliente debe estar registrado en el sistema. |
| Postcondición | El sistema muestra el historial de compras del usuario. |

### Flujo principal
1. El usuario accede al módulo de historial de compras.
2. El sistema busca las compras asociadas al usuario.
3. El sistema muestra la lista de compras realizadas.
4. El usuario puede consultar el detalle de cada compra.