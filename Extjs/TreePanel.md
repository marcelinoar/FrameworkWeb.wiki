## Treepanel con CheckBoxes

Para hacer un treepanel checked hay que crear un arbol normal pero devolver en cada hoja el atributo "checked" = true

    $item['checked'] = true;

Importante: si devolvemos "true" o 1 o lo que sea no funciona bien. Quedan los nodos con una especie de readOnly. Hay que devolver true sin comillas desde php.

## Nombre del nodo principal

El nodo principal de un treepanel no se tiene que llamar "root" por que es una palabra reservada del componente. Si le ponemos root va a empesar a tirar errores extraños

	reader: {
		type: 'json',
		rootProperty: 'arbol'	<<<---- Poner arbol u otra cosa.
	}

## Modelo de datos para Treepanel

Parece que los treepanel no usan modelos normales, quizas por eso pincha. Usan TreeModel. Ver

	Ext.define('myApp.TerritoryRoot', {
		extend: 'Ext.data.TreeModel',
		childType: 'myApp.Territory',
		fields: [{
			name: 'text',
			mapping: 'name'
		}]
	});

--------------------------

## Como hacer un treepanel que se cargue nodo por nodo

**View:**

	xtype: 'panel',
	width: '100%',
	layout	: 'fit',
	forceFit: true,
	autoScroll: true,
	items: [{
		xtype:'treepanel',
		width: '100%',
		name: 'trMenu',
		rootVisible: false,
		store: Ext.create ("Sistema.view.Sistema.Grupo.Menu.ListadoStore", {})
		columns: [
			{xtype: 'treecolumn', header: 'Menu', flex:1, dataIndex: 'nombre'}
		]
	}]

**Store:**

	Ext.define ("Sistema.view.Sistema.Grupo.Menu.ListadoStore", {
		extend:	"Ext.data.TreeStore",

		proxy: {
			type: 'ajax',
			url: 'Server/Sysgran/Aplicacion/Modulos/Sistema/Grupo/ReadMenuItems.php',
			reader: {
				type: 'json',
				rootProperty: 'menu'
			}
		}

**Datos:**

Cada vez que se abre un nodo se lee independientemente. Se pasa como parametro el id del nodo para leer y se espera que el server devuelva algo como esto:

	menu:[{"id":"236","text":"Configuracion de Menu","leaf":"true"}]

## Treepanel que se lee todo de una

**Listado:**

	xtype:'treepanel',
	width: '100%',
	name: 'trMenu',
	rootVisible: false,
	store: Ext.create ("Sistema.view.Sistema.Grupo.Menu.ListadoStore", {}),
	columns: [
		{xtype: 'treecolumn', header: 'Menu', flex:1, dataIndex: 'text'}
	]

** Store: **

	Ext.define ("Sistema.view.Sistema.Grupo.Menu.ListadoStore", {
		extend:	"Ext.data.TreeStore",
		proxy: {
			type: 'ajax',
			url: 'Server/Sysgran/Aplicacion/Modulos/Sistema/Grupo/ReadMenuItems.php',
			reader: {
				type: 'json'
			},
			root: {
				expanded: true
			}
		}
	})

Le sacamos la propiedad rootProperty al reader y agregamos el nodo root:{expanded:true}

** JSon: **
* El nodo root del que cuelga el arbol es "children"
* Las carpetas con elementos tienen que tener expanded:true
* Las carpetas sin elementos tienen que tener loaded:true
* Las hojas leaf:true

	{"children":[{"id":1,"text":"uno","checked":true,"expanded":true,"children":[{"id":2,"text":"dos","leaf":true,"checked":false},{"id":3,"text":"tres","leaf":true,"checked":false}]},{"id":4,"text":"cuatro","checked":true,"loaded":true}]}