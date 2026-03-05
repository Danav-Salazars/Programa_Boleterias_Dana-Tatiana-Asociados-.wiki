**RF1 – Crear Evento**

Elemento | Descripción
-- | --
Identificador | RF1
Nombre | Crear Evento
Historia de Usuario | Como usuario quiero crear un evento para habilitar la venta de boletas.
Datos requeridos | Nombre del evento
  | Fecha
  | Hora
  | Lugar
  | Patrocinador
  | Número total de boletas
  | Número de boletas por ubicación
Distribución de localidades | Zona A: 200 boletas
  | Zona B: 100 boletas
  | Zona C: 50 boletas



**RF2 – Comprar Boletas**
Elemento | Descripción
-- | --
Identificador | RF2
Nombre | Comprar Boletas
Historia de Usuario | Como usuario quiero comprar boletas para un evento para asegurar mi asistencia.
Datos solicitados | Nombre del evento
  | Identificación de la zona
  | Número de boletas
  | Método de pago
Métodos de pago permitidos | Tarjeta de crédito
  | Tarjeta débito
  | PSE
Información del comprador | Nombre del comprador
  | Identificación (cédula)
Restricciones | Máximo 10 boletas por compra
  | Puede comprar boletas de diferentes zonas
Regla de reserva | Las boletas se reservan por 24 horas
  | Si no se paga en ese tiempo, vuelven a estar disponibles
  | El control del tiempo se realiza mediante archivo de propiedades

**RF3 – Reportar Pago de Boletas**
Elemento | Descripción
-- | --
Identificador | RF3
Nombre | Reportar Pago
Historia de Usuario | Como usuario quiero reportar el pago de mis boletas reservadas para confirmarlas definitivamente.
El sistema debe | Solicitar número de identificación del comprador
  | Verificar existencia de reserva
  | Solicitar número de comprobante de pago
  | Validar que el valor pagado coincida con el valor real
Si el pago es correcto | Cambiar estado a “Pagada”
  | Asignar boletas al comprador

**RF4 – Ver Compras Realizadas**
Elemento | Descripción
-- | --
Identificador | RF4
Nombre | Ver Compras Realizadas
Historia de Usuario | Como usuario quiero ver mis compras realizadas para consultar su estado.
Información mostrada | Nombre del evento
  | Número de boletas compradas
  | Ubicaciones (Ejemplo: K11)
  | Valor a pagar
  | Estado (Reservada, Pagada, Cancelada por no pago)
  | Fecha del evento
Orden | Deben mostrarse desde la más reciente

**RF5 – Ver Eventos Disponibles**

Elemento | Descripción
-- | --
Identificador | RF5
Nombre | Ver Eventos Disponibles
Historia de Usuario | Como usuario quiero visualizar los eventos disponibles para decidir cuál reservar.
Información mostrada | Nombre del evento
  | Fecha del evento
  | Boletas disponibles por zona
Funcionalidad adicional | Permitir redirigir al proceso de reserva


Regla | Descripción
-- | --
RN001 | No se pueden vender más boletas de las disponibles


Regla | Descripción
-- | --
RN002 | Máximo 10 boletas por usuario en una compra


Regla | Descripción
-- | --
RN004 | Las boletas canceladas por no pago vuelven a estar disponibles


