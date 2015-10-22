# Pasos para la generacion de un ABM Maestro-Detalle

Caso: Drop Mesas de Juego

1. Ver la tabla en el diagrama y cuantos detalles tiene.
1. Cargar el registro en el fromulario de creacion de ABMS Maestro
	* Definir xtype
	* Buscar el nombre de la secuencia en el modelo
	* Buscar el nombre de la secuencia en el modelo
	* Cargar Campos Formualrio
		* no va el campo id de la tabla
		* Recordar poner el campo de relacion: 
			* Poner nombres que se entiendan, esto queda en la interfaz de la entidad. No usar el nombre de la tabla detalle
			* Poner "nada" en los campos que no corresponda
		
	* Cargar los campos del listado maestro:
		* Recordar que los nombres son los mismos que en el formulario
		* Recordar poner el codigo cuando corresponda
	
	* Cargar los detalles
		* Los datos de la cabecera son importantes
		* Los del formulario y el listado no. Poner almenos algo. (Esto es por que vamos a usar una lista de denominaciones)
		
1. Remangarse 
1. PHP
	* Entidades
		* Hacer las entidades detalle.
		* Hacer la entidad maestro
	* Testear Entidades (Este seria un buen momento)
	
	* Formulario Controller
	* Listado Controller

1. JS
