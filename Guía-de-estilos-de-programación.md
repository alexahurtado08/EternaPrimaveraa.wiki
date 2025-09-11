# Estilo de programación 

## 1. Arquitectura limpia y modular:
Dividir apps según su dominio.
Mantener cada app con su modelo, vista, template y url. 

## 2. Convención de nombres
### Clases: 
Notación CamelCase 
### Funciones/métodos:
Notación nake_case
### Variables:
Notación snake_case
### Templates:
Notación snake_case
### Archivos:
Minu´scula con guión bajo

## 3. Separación de responsabilidades 
### Modelos:
Solo lógica de datos

### Vistas:

Solo control de flujo 
### Templates:

Sin lógica compleja 
### Forms: 

Validación de entradas

### Services/Utils:
Lógica de negocio reutulizable 

## 4. Plantillas reutilizables:

### Base template: 
Con extends para todo 

### Fragmentos:
Usar fragmentos reusables como navbar y footer