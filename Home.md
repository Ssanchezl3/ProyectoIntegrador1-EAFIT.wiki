Welcome to the ProyectoIntegrador1-EAFIT wiki!



1. Introduction

1.1. Purpose
El propósito de esta aplicación es facilitar la comercialización de productos agrícolas y la subasta de ganado, actuando como un intermediario entre los campesinos y granjeros con franquicias más grandes. La plataforma proporcionará herramientas para gestionar ventas, facilitar la comunicación entre compradores y vendedores, y optimizar los procesos de transporte y logística.

1.2. Scope
Este software abarcará dos principales funcionalidades:

Intermediación en la venta de productos agrícolas

Permitirá que los campesinos registren y publiquen sus productos.
Los compradores podrán visualizar los productos disponibles y realizar pedidos.
Se facilitará la logística de entrega mediante coordinación con transportistas.
Intermediación en subastas de ganado

Se habilitarán subastas en línea para la compra y venta de ganado.
La aplicación permitirá gestionar pujas en tiempo real.
Se facilitará la comunicación entre compradores y vendedores.
Se organizará el transporte del ganado vendido.
La aplicación beneficiará tanto a pequeños productores como a grandes franquicias, permitiendo mejorar la comercialización y reduciendo intermediarios tradicionales.

1.3. Product Overview
1.3.1. Product perspective
Este sistema se integrará con herramientas externas para la gestión de pagos, logística y comunicación, asegurando que las transacciones sean seguras y eficientes. Además, tendrá interfaces con sistemas de transporte para coordinar la entrega de productos y ganado.

1.3.2. Product functions
Registro de usuarios (campesinos, compradores y transportistas).
Publicación de productos agrícolas con precios y disponibilidad.
Gestión de subastas de ganado con pujas en tiempo real.
Plataforma de mensajería para comunicación entre compradores y vendedores.
Coordinación logística para la entrega de productos y ganado.
1.3.3. User characteristics
Los usuarios de la plataforma incluyen:

Campesinos y pequeños productores con conocimientos básicos en tecnología.
Compradores y franquicias con experiencia en comercio agrícola.
Transportistas que facilitarán la entrega de productos y ganado.
La interfaz será intuitiva para que cualquier usuario pueda utilizar la aplicación sin necesidad de experiencia técnica avanzada.

1.3.4. Limitations
Dependencia de conexión a Internet para el acceso a la plataforma.
Restricciones logísticas en zonas rurales con difícil acceso.
Regulaciones gubernamentales sobre la comercialización de ganado y productos agrícolas.

1.4. Definitions
Subasta: Proceso en el que compradores realizan ofertas por un producto o ganado, y el mejor postor gana.
Intermediario: Plataforma que facilita la conexión entre vendedores y compradores sin poseer los productos.
Puja: Oferta realizada por un comprador en una subasta.
Logística: Planificación y ejecución del transporte de productos o ganado.

2. References
Normativas de comercialización de productos agrícolas.
Regulaciones sobre la venta y transporte de ganado.
Tecnologías de pago en línea.
Estándares de seguridad en aplicaciones web.

3. Specific requirements

3.1. External interfaces
Interfaz de usuario: Aplicación web y móvil con navegación intuitiva.
Interfaz de pago: Integración con pasarelas de pago como PayPal o Stripe.
Interfaz de mensajería: Chat en tiempo real para comunicación entre usuarios.
Interfaz de logística: Conexión con servicios de transporte para coordinar entregas.

3.2. Functions
Se definirán al menos 20 requerimientos funcionales, incluyendo:

Registro y autenticación de usuarios.
Publicación de productos y gestión de inventario.
Creación y gestión de subastas.
Notificaciones en tiempo real para pujas y compras.
Procesamiento de pagos en línea.
Coordinación de transporte de productos y ganado.

3.3. Usability requirements
Interfaz accesible para usuarios con poca experiencia tecnológica.
Plataforma optimizada para dispositivos móviles.
Sistema de soporte y asistencia en línea.
Integración con asistentes de voz para facilitar su uso.
Guías interactivas para el registro y uso de la plataforma.

3.4. Performance requirements
Soporte para al menos 1000 usuarios concurrentes.
Procesamiento de transacciones en menos de 2 segundos.
Baja latencia en actualizaciones de pujas en tiempo real.
Respaldo de datos automático cada 24 horas.
Disponibilidad del sistema del 99.9%.

3.5. Logical database requirements
Base de datos con estructura relacional para productos, usuarios y transacciones.
Registro de historial de pujas y compras.
Integridad referencial entre usuarios, productos y transportistas.
Encriptación de datos sensibles como credenciales y pagos.
Políticas de retención de datos por 5 años.

3.6. Design constraints
Cumplimiento de estándares de seguridad para comercio electrónico.
Restricciones de compatibilidad con navegadores y dispositivos móviles.
Dependencia de servicios de terceros para pagos y logística.


4.0. 
(Falta el registro de los videos pero se realizara en el lapso de el proximo dia)

5.0

Requerimientos funcionales (FR)

Módulo de Usuarios

FR01 - Registro de usuarios: El sistema debe permitir que campesinos, compradores y transportistas se registren con un correo electrónico y contraseña.
FR02 - Autenticación de usuarios: Los usuarios deben iniciar sesión con su correo y contraseña, con opción de recuperación de cuenta.
FR03 - Gestión de perfiles: Los usuarios podrán editar su perfil, incluyendo información personal y preferencias.
Módulo de Venta de Productos
FR04 - Publicación de productos: Los campesinos podrán subir información de sus productos, incluyendo nombre, precio, cantidad y descripción.
FR05 - Catálogo de productos: Los compradores podrán navegar y filtrar productos según categoría, precio y ubicación.
FR06 - Sistema de pedidos: Los compradores podrán añadir productos a un carrito y generar una orden de compra.
FR07 - Notificaciones de compra: El sistema enviará notificaciones al vendedor cuando un comprador realice un pedido.

Módulo de Subastas de Ganado

FR08 - Creación de subastas: Los campesinos podrán crear subastas con información del ganado, precio base y duración.
FR09 - Gestión de pujas en tiempo real: Los compradores podrán hacer ofertas en tiempo real y ver el historial de pujas.
FR10 - Cierre automático de subastas: La subasta finalizará cuando el tiempo se agote y se notificará al mejor postor.
FR11 - Confirmación de compra en subasta: Una vez terminada la subasta, el vendedor podrá aceptar o rechazar la venta al mejor postor.

Módulo de Logística y Transporte

FR12 - Registro de transportistas: Los transportistas podrán registrarse y ofrecer servicios de transporte.
FR13 - Asignación de transportistas: El sistema sugerirá transportistas disponibles para la entrega de productos o ganado.
FR14 - Seguimiento de entregas: Los usuarios podrán rastrear el estado de la entrega en tiempo real.
FR15 - Notificaciones de entrega: Se enviarán alertas a compradores y vendedores sobre el estado del transporte.

Módulo de Pagos y Seguridad

FR16 - Integración con pasarelas de pago: El sistema permitirá pagos electrónicos mediante plataformas como PayPal o Stripe.
FR17 - Generación de facturas: Al completar una compra, se generará automáticamente una factura digital para el comprador y el vendedor.
FR18 - Protección contra fraudes: Se implementarán medidas de seguridad para evitar transacciones fraudulentas.

Módulo de Comunicación

FR19 - Chat en tiempo real: Los compradores y vendedores podrán comunicarse mediante un sistema de mensajería integrada.
FR20 - Soporte y asistencia: Se dispondrá de un sistema de soporte donde los usuarios podrán solicitar ayuda o reportar problemas.

- Las reuniones semanales se agendaron con el equipo para los sabados a las 4pm y se dejara registro aqui: 






