Para usar objetos con varios niveles de anidamiento (mas de 1) es necesario que el modelo referenciado en segundo nivel tenga en el proxy lo siguiente:

```
	proxy: {
		type: 'memory',
		writer: {
			writeAllFields: true,
			allDataOptions: {
				associated: true
			}
		}
	}
```

Por ejemplo tenemos el siguente modelo de 3 niveles: HojaDeRuta->OperacionHojaDeRuta->AtributoOperHRuta

### HojaDeRuta.js ###
```
Ext.define ('Sistema.view.Produccion.model.HojaDeRuta', {
	extend: 'Ext.data.Model',
	requires: [
		'Sistema.view.Produccion.model.OperacionHojaDeRuta'
	],
	fields: [
		{name: 'codigo'},
		{name: 'operaciones'}
	],
	hasMany: [{
		model: 'Sistema.view.Produccion.model.OperacionHojaDeRuta',
		name: 'operaciones'
	}],

	proxy: {
		type: 'ajax',
		api: {
			read:    'Server/Sysgran/Aplicacion/Modulos/Produccion/HojaDeRuta/FormularioController.php?f=Leer',
			create:  'Server/Sysgran/Aplicacion/Modulos/Produccion/HojaDeRuta/FormularioController.php?f=Crear',
			update:  'Server/Sysgran/Aplicacion/Modulos/Produccion/HojaDeRuta/FormularioController.php?f=Actualizar',
			destroy: 'Server/Sysgran/Aplicacion/Modulos/Produccion/HojaDeRuta/FormularioController.php?f=Borrar'
		},
		reader: {
			type: 'json',
			rootProperty: 'root'
		},
		writer: {
			writeAllFields: true,
			allDataOptions: {
				associated: true
			}
		}
	}
});

```

### OperacionHojaDeRuta.js ###
```
Ext.define ('Sistema.view.Produccion.model.OperacionHojaDeRuta', {
	extend: 'Ext.data.Model',
	requires: [
		'Sistema.view.Produccion.model.AtributoOperHRuta'
	],
	fields: [
		{name: 'codigo'},
		{name: 'atributos'}
	],
	hasMany: [{
		model: 'Sistema.view.Produccion.model.AtributoOperHRuta',
		name: 'atributos'
	}],

	proxy: {
		type: 'memory',
		writer: {
			writeAllFields: true,
			allDataOptions: {
				associated: true
			}
		}
	}
});
```

### AtributoOperacionHRuta ###
```
Ext.define ('Sistema.view.Produccion.model.AtributoOperHRuta', {
	extend: 'Ext.data.Model',
	fields: [
		{name: 'nombre'},
		{name: 'valor'}
	],
	proxy: {
		type: 'memory'
	}
});
```

Para comprobar el funcionamiento de esto podemos hacer lo siguiente:

```
var hdr = Ext.create ("Sistema.view.Produccion.model.HojaDeRuta", {id:1});
hdr.load ();
hdr.save ();
```
y veremos que se guardan y leen los tres niveles de anidamiento.
