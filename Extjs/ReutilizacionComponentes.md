# Reutilizacion, creacion y destruccion de componentes

Si abro una grilla dentro de una ventana de busqueda me muestra la columna de edicion. Si luego la abro en los tabs tambien lo hace. Parece como si no se estuviera destruyendo y creando de nuevo ese componente. Investigar que esta pasando. Pasa lo mismo con la columna de seleccion multiple y con las grillas de denominaciones del abm de rendiciones. A estas ultimas tengo que pisarle los valores al abrirlas por que sino vienen con los valores viejos!

### Actualizacion
Me parece que con los xtype, lo que se logra es que exista una unica instancia de cada elemento definido por un xtype en el sistema corriendo, y las administra js. Entonces no es un error lo que esta pasando, pareceria que es una consecuencia de esto ultimo.

### Actualizacion 2
Efectivamente eso es lo que esta pasando. Para solucionarlo desde el framework lo que estoy haciendo es llamar a la funcion que configura el modo de vista del listado cada vez que cierro una ventana de busqueda. De esta forma los listados que estaban abiertos quedan correctamente configurados y no aparecen columnas de mas.

### Actualizacion 3 - Como destruir los stores ya utilizados
El problema es el siguiente. Abro un listado desde el menu y luego abro el mismo listado desde una ventana de busqueda. El store es el mismo, es decir que si cambio la configuracion de vista o cualquier cosa desde un listado, los cambios se replican en el otro. 

Lo mismo sucede si dentro de un abm estoy mostrando una grilla (esto no pasa con las grillas para las que directamente uso como store la clase de asociacion del modelo) y abro dos instancias del mismo abm, con objetos distintos. Aca lo que pasa es que como hay un unico store asociado a la grilla se repiten los datos de una instancia en otra! alto problema!...

Lo que hay que hacer para solucionar esto es crear el store de forma tal que quede privado a la grilla. Entonces no se reutilizan entre varias instancias de la grilla. Esto se hace agregando el codigo de creacion del store en la funcion init() de la grilla, por ejemplo asi:

```
var st = Ext.create ('Sistema.view.Produccion.FormulaDeProduccion.ListadoGrillaStore', {autoDestroy:true, id:'abracadabra'});
var grilla = this.getView ().down ('prod-form-ListadoGrilla');
grilla.reconfigure (st);
```

**Destruccion del store:** Hacer esto puede generar que se cree un store por cada vez que se abre la grilla y que ese store no se destruya mas. Para solucionar estoy que se destruya al mismo tiempo que la grilla seteamos la propiedad autoDestroy:true
