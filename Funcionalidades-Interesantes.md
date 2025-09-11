# 1. Dashboard con estadísticas en tiempo real

-Descripcion: El sistema cuenta con un panel de control exclusivo para administradores, donde se concentran las principales métricas de la plataforma. Este dashboard muestra en tiempo real información como:

Número total de usuario, número de productos, número de pedidos,total de pagos, dos graficas de pedidos por estado, 

Gracias a la integración con Chart.js, los datos se visualizan en gráficas dinámicas, facilitando la toma de decisiones estratégicas. Esto convierte la plataforma en una herramienta no solo transaccional, sino también analítica.

-Archivo: usuarios/views.py

-Línea de inicio:@staff_member_required\ndef dashboard_admin(request): →  línea 78.

# 2. Exportar pedidos en Excel

-Descripción: El administrador tiene la posibilidad de exportar en un archivo Excel todos los pedidos que estén en estado "pagado". Esta funcionalidad genera un informe que no solo incluye el encabezado con datos del pedido (id,usuario,direccion, fecha, estado y total), sino también el detalle de los productos seleccionados por el cliente.

-Archivo: pedidos/views.py

-Línea de inicio: def exportar_pedidos_excel(request): → línea 137.

# 3. Generación de PDF de confirmación de pedido
-Descripción: Cada vez que un usuario realiza un pedido, el sistema genera automáticamente un PDF con el detalle del pedido: usuario, dirección, fecha, total, estado de pago, estado del pedido y los productos comprados con cantidad, precio y subtotal. Este PDF se descarga o se puede enviar por correo al usuario como comprobante.

-Archivo: pedidos/views.py

-Línea de inicio: def pedido_pdf(request, pedido_id): → aprox. línea 120.

# 4. Filtrar Reservas por Fecha, Personas y Plan

-Descripción: En la sección de gestión de reservas, los administradores pueden aplicar filtros personalizados para localizar más rápido las reservas de clientes. Los criterios disponibles son:

Fecha de llegada: permite consultar únicamente las reservas que inician en una fecha específica.

Número de personas: útil para identificar reservas familiares, grupales o individuales.

Tipo de plan: se puede discriminar entre planes Básico, Premium o VIP.

-Archivo: reservas/views.py

-Línea de inicio: def lista_reservas(request): → aprox. línea 18.




