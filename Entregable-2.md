# Correcciones realizadas:

Para esta entrega se realizaron varias correcciones propuestas por el docente en la entrega pasada, la mayoría de estas apuntando al tema estético de la app. 
* Corrección de colores: Se verificó que los botones tuvieran colores que fueran más acordes al estilo general de la aplicación.
* Visualización del dashboard: Ahora al ingresar al panel de administrador, el dashboard es lo primero que se observa.
* Mejora de formularios: Los formularios como el de registro de usuario, inicio de sesión y registro de producto fueron mejorados estéticamente.
* Mejora de html: Algunas vistas como las de "Mis pedidos" y el carrito fueron mejoradas estéticamente para dar una mejor experiencia al usuario. 
* Logo: Se agregó el logo del emprendimiento en la navbar.

# Diagrama de arquitectura actualizado

![Imagen de WhatsApp 2025-11-07 a las 10 04 45_887021c1](https://github.com/user-attachments/assets/46b020d3-1fa6-4630-a310-85af19640a01)

# Entrega actual
## Traducción
Actualmente el sistema se encuentra habilitado para ser usado en 2 idiomas, inglés y español, esto puede ser seleccionado desde la navbar en donde se encontrará un menú desplegable.

## Prubas unitarias simples:

En el código se implementaron 3 pruebas sunitarias simples, 2 en la app usuarios, que evalúan la eficacia del registro de usuarios en el caso en que la información sea correcta o la información contenga algún error.
La tercera prueba se implementó en la app pedidos y se realizó para evaluar la correcta creación de pedidos.
Todas las pruebas aplicadas fueron exitosas. 

##  Nuestro servicio web implementado consiste en un listado JSON de los productos disponibles en nuestra página, con su id, nombre, precio, cantidad y con un enlace directo a la visualización de cada producto. 

## Consumo Api externa 

En nuestro caso estamos consumiendo la Api de OpenWeater, esta Api nos permite obtener el clima de varias ciudades, en nuestro caso la estamos usando con el municipio de Barbosa ya que allí se encuentra ubicada la finca, esta es visible en todas las páginas de nuestra app en la navbar, su principal funcionalidad es observar el estado del clima en caso de que estes interesado en programar uan reserva.

## Inversión de dependencias

La inversión de dependencias en nuestro caso se aplicó con el tema de descarga de archivos PDF y Excel para el administrador como reportes. 
Se aplicó Una interfaz report_generator y 2 clases concretas: pdf_report_generator y excel_report_generator, esto nos permitió que el proceso estuviera más centralizado y que las vistas fueran mucho más simples.

## Despliegue 

El despliegue del sistema fue realizado usando Docker y una instancia EC2 de AWS 

