**HU001 – Crear Evento**
Identificador | HU001
-- | --
Nombre | Crear Evento
Descripción | Como usuario administrador quiero crear un evento ingresando su información para habilitar la venta y gestión de boletas dentro del sistema.
Criterios de aceptación | • El nombre del evento no puede estar vacío
  | • La fecha debe ser válida
  | • La hora debe tener formato correcto
  | • El número total de boletas debe coincidir con la suma de las zonas
  | • No debe existir un evento con el mismo nombre y fecha
  | • El evento debe guardarse correctamente y mostrarse en la lista
Autor | Tatiana Bravo / Dana Salazar

Criterio | Comentario | Realizado por | Solucionado
-- | -- | -- | --
Independiente | Puede desarrollarse como módulo propio dentro del sistema | Tatiana Bravo / Dana Salazar | Sí
Negociable | Se pueden ajustar campos o validaciones sin cambiar el objetivo principal | Tatiana Bravo / Dana Salazar | Sí
Valiosa | Permite habilitar la venta de boletas y la gestión de eventos | Tatiana Bravo / Dana Salazar | Sí
Estimable | Se puede calcular el tiempo de desarrollo según las validaciones requeridas | Tatiana Bravo / Dana Salazar | Sí
Pequeña | Se enfoca únicamente en la creación del evento | Tatiana Bravo / Dana Salazar | Sí
Testeable | Puede verificarse mediante validaciones y pruebas funcionales | Tatiana Bravo / Dana Salazar | Sí




**HU002 – Comprar Boletas**
Identificador | HU002
-- | --
Nombre | Comprar Boletas
Descripción | Como usuario quiero comprar boletas para un evento seleccionando zona y método de pago para asegurar mi asistencia antes de que se agoten.
Criterios de aceptación | • El usuario puede comprar máximo 10 boletas por compra
  | • Puede comprar boletas de diferentes zonas
  | • No se pueden vender más boletas de las disponibles
  | • Debe registrar nombre y cédula del comprador
  | • Las boletas se reservan por 24 horas
  | • Si no se paga en 24 horas, la reserva se cancela automáticamente
  | • El estado inicial debe ser "Reservada"
Autor | Tatiana Bravo / Dana Salazar

Criterio | Comentario | Realizado por | Solucionado
-- | -- | -- | --
Independiente | Funciona como proceso propio dentro del sistema | Tatiana Bravo / Dana Salazar | Sí
Negociable | Se pueden modificar métodos de pago o reglas de compra | Tatiana Bravo / Dana Salazar | Sí
Valiosa | Permite al usuario asegurar su asistencia al evento | Tatiana Bravo / Dana Salazar | Sí
Estimable | El esfuerzo puede calcularse según validaciones y control de reservas | Tatiana Bravo / Dana Salazar | Sí
Pequeña | Se limita al proceso de compra y reserva | Tatiana Bravo / Dana Salazar | Sí
Testeable | Se puede validar mediante pruebas de disponibilidad, límite y reserva | Tatiana Bravo / Dana Salazar | Sí




**HU003 – Reportar Pago de Boletas**
Identificador | HU003
-- | --
Nombre | Reportar Pago
Descripción | Como usuario quiero reportar el pago de mis boletas reservadas para confirmar definitivamente mi compra y asegurar mis asientos.
Criterios de aceptación | • El sistema debe solicitar la cédula del comprador
  | • Debe verificar que exista una reserva activa
  | • Debe solicitar número de comprobante de pago
  | • Debe validar que el valor pagado sea correcto
  | • Si el pago es correcto, el estado cambia a "Pagada"
  | • Las boletas se asignan al comprador
Autor | Tatiana Bravo / Dana Salazar

Criterio | Comentario | Realizado por | Solucionado
-- | -- | -- | --
Independiente | Es un proceso separado del registro y compra | Tatiana Bravo / Dana Salazar | Sí
Negociable | Se puede ajustar el método de validación del pago | Tatiana Bravo / Dana Salazar | Sí
Valiosa | Permite confirmar definitivamente la compra del usuario | Tatiana Bravo / Dana Salazar | Sí
Estimable | Puede estimarse según las validaciones del sistema | Tatiana Bravo / Dana Salazar | Sí
Pequeña | Solo gestiona la confirmación de pago | Tatiana Bravo / Dana Salazar | Sí
Testeable | Se comprueba validando reserva existente y coincidencia del valor pagado | Tatiana Bravo / Dana Salazar | Sí




**HU004 – Ver Compras Realizadas**
Identificador | HU004
-- | --
Nombre | Ver Compras Realizadas
Descripción | Como usuario quiero consultar el listado de mis compras realizadas para verificar su estado y detalles del evento.
Criterios de aceptación | • Debe mostrar nombre del evento
  | • Número de boletas compradas
  | • Ubicaciones asignadas
  | • Valor total a pagar
  | • Estado (Reservada, Pagada, Cancelada por no pago)
  | • Fecha del evento
  | • Deben mostrarse ordenadas desde la más reciente
Autor | Tatiana Bravo / Dana Salazar

Criterio | Comentario | Realizado por | Solucionado
-- | -- | -- | --
Independiente | No depende directamente de otros procesos activos | Tatiana Bravo / Dana Salazar | Sí
Negociable | Se pueden ajustar los campos mostrados en el listado | Tatiana Bravo / Dana Salazar | Sí
Valiosa | Permite al usuario verificar el estado de sus compras | Tatiana Bravo / Dana Salazar | Sí
Estimable | Es funcionalidad de consulta sencilla de estimar | Tatiana Bravo / Dana Salazar | Sí
Pequeña | Se limita a mostrar información almacenada | Tatiana Bravo / Dana Salazar | Sí
Testeable | Se puede validar revisando el orden y los datos mostrados | Tatiana Bravo / Dana Salazar | Sí



**HU005 – Ver Eventos Disponibles**
Identificador | HU005
-- | --
Nombre | Ver Eventos Disponibles
Descripción | Como usuario quiero visualizar los eventos disponibles para elegir cuál reservar según disponibilidad y fecha.
Criterios de aceptación | • Debe mostrar nombre del evento
  | • Fecha del evento
  | • Boletas disponibles por zona
  | • Desde esta pantalla se debe poder iniciar la reserva
Autor | Tatiana Bravo / Dana Salazar

Criterio | Comentario | Realizado por | Solucionado
-- | -- | -- | --
Independiente | Funciona como módulo de consulta independiente | Tatiana Bravo / Dana Salazar | Sí
Negociable | Se puede modificar la forma de visualización de eventos | Tatiana Bravo / Dana Salazar | Sí
Valiosa | Permite al usuario conocer la oferta disponible | Tatiana Bravo / Dana Salazar | Sí
Estimable | Es funcionalidad simple de listar información | Tatiana Bravo / Dana Salazar | Sí
Pequeña | Se enfoca únicamente en mostrar eventos | Tatiana Bravo / Dana Salazar | Sí
Testeable | Se puede validar verificando la información mostrada | Tatiana Bravo / Dana Salazar | Sí

