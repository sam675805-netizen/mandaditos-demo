# MandadoYa · Demo de servicio de mandados

Aplicación demo (un solo `index.html`, sin dependencias) de un servicio de mandados/errands con reparto, inspirada en el formato "Mandaditos" de Directaurante. Datos 100% ficticios; todo el estado vive en el navegador (localStorage).

**Demo en vivo:** https://sam675805-netizen.github.io/mandaditos-demo/

## Qué incluye

### Vista Cliente
- Catálogo de mandados: Productos frescos, Farmacia, Documentos y Paquetería.
- Solicitud con descripción, direcciones de recolección y entrega, zona, forma de pago y tarifa calculada al momento (tarifa base por zona + costo por km).
- Seguimiento del pedido: SOLICITADO → EN CAMINO → ENTREGADO, con mapa y ubicación simulada en tiempo real.
- Tarjeta del conductor asignado (nombre, calificación, vehículo y placas).
- Pantalla "¡Entregado con éxito!" con hora de entrega y calificación por estrellas.
- Botón para enviar el pedido al negocio por WhatsApp con el detalle ya escrito.
- Historial de pedidos y buzón con avisos y mensajes.

### Panel de Operador
- Solicitudes recibidas con aviso de NUEVO, asignación de conductor, inicio de ruta, entrega y cancelación.
- Mapa con unidades en ruta.
- Zonas y tarifas editables (tarifa base, km promedio, costo por km).
- Resumen del día: pedidos, entregados, ingresos y calificación promedio.
- Configuración del negocio: nombre y WhatsApp que recibe los pedidos.

## Uso

Abre `index.html` en cualquier navegador o visita el demo en vivo. Arriba a la derecha se cambia entre el rol **Cliente** y **Operador**. El pedido de ejemplo (María López, Farmacia) permite probar el flujo completo: asignar conductor en el panel, iniciar ruta, ver el avance en el mapa del cliente y marcar entregado para calificar.

Escenarios rápidos para capturas: abrir con `#esc=home`, `#esc=form`, `#esc=solicitado`, `#esc=en-camino`, `#esc=entregado`, `#esc=operador`, `#esc=zonas`, `#esc=mapa`, `#esc=buzon`, `#esc=asignar`.

## Licencia

MIT. Código abierto con fines de demostración.
