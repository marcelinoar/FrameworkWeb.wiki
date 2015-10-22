# Framework Web
Framework web basado en Extjs, PHP y PostgreSQL que puede ser utilizado como base para desarrollar cualquier módulo de un sistema de gestión del tipo ERP.

Ventajas del Framework:

* Diseño de arquitectura modular y escalable.
* Excelente nivel de performance
* Basado en componentes de código fuente abierto
* Alto nivel de reutilización de componentes

El framework cuenta con un generador de código fuente que permite automatizar la creación de ABMs del tipo Tabla y Maestro-Detalle

## Arquitectura
Arquitectura web distribuida en 2 capas principales:

* Capa de presentación: ExtJS sobre Javascript 
* Capa de servicios: Implementada sobre PHP, expone Webservices JSON
* Capa de persistencia: Modelo de persistencia datos que utiliza el patron ActiveRecord

## Generador de Código
El generador de código es un proyecto independiente del framework y permite generar automáticamente distintos tipos de pantallas.


