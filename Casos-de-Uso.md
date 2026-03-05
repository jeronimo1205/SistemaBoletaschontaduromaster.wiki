## Casos de Uso

| Código | Nombre corto | Prioridad |
|------|-------------|-----------|
| [CU01](#cu01---crear-evento) | Crear evento | Alta |
| [CU02](#cu02---comprar-boletas) | Comprar boletas | Alta |
| [CU03](#cu03---reportar-pago) | Reportar pago | Alta |
| [CU04](#cu04---ver-compras) | Ver compras | Media |
| [CU05](#cu05---ver-eventos-disponibles) | Ver eventos disponibles | Media |

---

## CU01 - Crear evento

| Campo | Información |
|------|-------------|
| **Actor** | Organizador |
| **Descripción** | Permite registrar un nuevo evento ingresando nombre, fecha, hora, lugar, patrocinador y cantidad de boletas por zona. |
| **Precondición** | El usuario debe estar en el sistema. |
| **Flujo principal** | 1. El organizador ingresa la información del evento.<br>2. Define la cantidad de boletas por zona.<br>3. El sistema guarda el evento.<br>4. El evento queda disponible en la lista de eventos. |
| **Postcondición** | El evento queda registrado en el sistema. |

---

## CU02 - Comprar boletas

| Campo | Información |
|------|-------------|
| **Actor** | Comprador |
| **Descripción** | Permite a un usuario comprar o reservar boletas para un evento. |
| **Precondición** | Deben existir eventos disponibles. |
| **Flujo principal** | 1. El usuario selecciona un evento.<br>2. Elige la zona y cantidad de boletas.<br>3. Ingresa sus datos personales.<br>4. El sistema registra la compra como reservada. |
| **Postcondición** | Las boletas quedan reservadas por 24 horas. |

---

## CU03 - Reportar pago

| Campo | Información |
|------|-------------|
| **Actor** | Comprador |
| **Descripción** | Permite registrar el pago de una compra realizada. |
| **Precondición** | Debe existir una compra reservada. |
| **Flujo principal** | 1. El usuario ingresa su número de identificación.<br>2. Registra el número de comprobante.<br>3. El sistema verifica el valor.<br>4. Si coincide, confirma la compra. |
| **Postcondición** | La compra cambia a estado pagada. |

---

## CU04 - Ver compras

| Campo | Información |
|------|-------------|
| **Actor** | Comprador |
| **Descripción** | Permite consultar el historial de compras realizadas. |
| **Precondición** | El usuario debe haber realizado compras. |
| **Flujo principal** | 1. El usuario consulta su historial.<br>2. El sistema muestra las compras realizadas.<br>3. Se visualiza el estado de cada compra. |
| **Postcondición** | El usuario visualiza su historial de compras. |

---

## CU05 - Ver eventos disponibles

| Campo | Información |
|------|-------------|
| **Actor** | Comprador |
| **Descripción** | Permite consultar los eventos disponibles para comprar boletas. |
| **Precondición** | Deben existir eventos registrados. |
| **Flujo principal** | 1. El usuario abre la lista de eventos.<br>2. El sistema muestra los eventos disponibles.<br>3. El usuario puede seleccionar uno para comprar boletas. |
| **Postcondición** | El usuario puede iniciar el proceso de compra. |