# Hacer un formulario Maestro/detalle usando datos de GetInfoFormulario
La clase ListadoController del detalle va a tener dos metodos, uno para recibir los listados (uno para recibir la tabla vacia y la tabla de contenidos) y otro para devolver los listados con los datos editados por el usuario.

Estos metodos van a ser:

* CargarDatos (tabla_vacia, datos)
* ObtenerStoreModificado (store)

## Lectura
Leemos el contenido de la grilla de GetInfoFormulario. Entonces, asumimos que la info de la grilla viene dentro del objeto que recibimos al hacer la llamada, por ejemplo:
```
datos_formulario.contenidoGrilla
```

Estamos recibiendo un array de datos, no es algo que podamos meter en un store por que no es un array de modelos. Entonces lo tenemos que cargar al store de la grilla detalle usando la funcion:

```
store.loadData ()
```

Como convencion implementamos en el ListadoController del detalle la funcion CargarDatos () que recibe el array que viene en datos_formulario y el campo con los detalles de la entidad

### Tips

* La Grilla detalle tiene que tener un store y un modelo asociados.
* Las modificaciones a los datos hay que hacerlas sobre el array y despues asociarlo al store de la grilla.

```
		var i;

		datos_registro.each (function (e) {
			for (i = 0; i < tabla_vacia.length; i++) {
				if (tabla_vacia[i].entidadId == e.get('entidadId') && tabla_vacia[i].permisoCustomId == e.get('permisoCustomId')) {
					tabla_vacia[i].aplicar = true;
				}
			}
		});

		this.getView ().down ('grid').store.loadData (tabla_vacia);
```

## Devolucion de los datos
La devolucion de datos la hacemos por medio de la funcion ObtenerStoreModificado (store), esta funcion recibe el store de la entidad y lo modifica con los datos que se obtienen de la pantalla. Despues se envian al server.

Lo hacemos de la siguiente forma:

```
		var grilla;

		store.removeAll ();
		this.setModificado ();
		grilla = this.getView ().down ('grid');

		grilla.store.each (function (e) {
			if (e.get ('aplicar')) {
				store.add (e);
			}
		});
```