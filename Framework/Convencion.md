# Convencion de parametros para formularios y listados

## ListadoWS

### Parametros pertenecen al Controller

Dentro de la estructura **Params**

|Parametro				| Descripcion					   													    |
|-----------------------|---------------------------------------------------------------------------------------|
|**comboFiltrosUrl** 	| Url al script que genera los listados de los combos de filtro							|
|**nuevaEntidad** 		| Nombre de la clase de la pantalla que se abrira al hacer click en el boton "Nuevo"	|
|**editarEntidad** 		| Nombre de la clase de la pantalla que se abrira al hacer click en el boton "Editar"	|
|**xtypeListado** 		| xtype del listado de la pantalla														|
|**ventanaMaximizable**	| Indica si la ventana es maximizable o no												|
|**ventanaMaximized** 	| Indica si la ventana aparece maximizada												|
|**ventanaModal** 		| Indica si las ventanas de edicion se muestran como modales							|
|**verColEditar** 		| Indica si se muestra la columna editar en el listado									|
|**verColBorrar** 		| Indica si se muestra la columna borrar en el listado									|
|**anchoVentana** 		| Ancho sujerido para la ventana que contiene el listado								|
|**altoVentana** 		| Atura sujerida para la ventana que contiene el listado								|
|**modoEjecucion** 		| Modo de ejecucion por defecto															|

### Parametros pertenecientes al Listado

Dentro de la estructura **ParamsEntrada**

|Parametro				| Descripcion					   								|
|-----------------------|---------------------------------------------------------------|
|**modoEjecucion** 		| Modo de ejecucion del listado. Puede ser Seleccion o Vista.	|
|**verColEditar** 		| Pisa el valor de params.VerColEditar 							|
|**verColBorrar** 		| Pisa el valor de params.VerColBorrar							|

Dentro de la estructura **DatosRetorno**

|Parametro				| Descripcion					   													    						|
|-----------------------|---------------------------------------------------------------------------------------------------------------|
|**itemsSeleccionados** | Array de objetos devuelto a la pantalla invocadora cuando se abre el listado con modo de ejecucion "seleccion"|

### Metodos exportados

* CargarStoreParams ()
* GetOnNuevoParamsEntrada ()
* GetOnEditarParamsEntrada ()
* GuardarItemSeleccionado ()
* CargarParametrosFiltro ()

## Formulario WS

## ListadoDetalle

## FormularioDetalle

