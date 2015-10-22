## Xtypes
Se pueden usar xtypes para definir alias de los componentes y no tener que crearlos usando Ext.create ("", {}); De esta forma ademas Ext maneja la creacion en forma "lazy" Osea, que los crea a medida que van siendo usados y no de una.

Los componentes visuales se definen como "widget.xtypedelcomponente", los stores como "store.xxx" etc.

**Textual1:**
There's a common misunderstanding about xtypes that comes from how things worked in the ExtJS 2 days. The docs are wrong too. If you do something like this it will create the child components immediately, not lazily:
```
Ext.create('Ext.panel.Panel', {
    ...
    items: [{
        xtype: ...
    }]
});
```
Though xtypes can offer lazy instantiation, in 99% of cases where people believe they are getting some sort of laziness benefit they actually aren't.

Lazy rendering is a separate issue, components like tabpanel do lazily render their children unless you force them to render the children up front. Nevertheless, the child components are instantiated immediately.

**Textual2:**
Technically it is lazy instantiation. It is being created when needed. Here is a more in depth example:
```
Ext.define('MyWin', {
    extend : 'Ext.window.Window',

    initComponent: function() {
        var me = this;

        Ext.apply(me, {
            items : me.buildItems()
        });

        me.callParent(arguments);
    },

    buildItems: function() {
        return [
            {
                xtype : 'container',
                html  : 'Not gonna be created till needed'
            }
        ];
    }
});
```
So having a JS Object with two key/value pairs is very small. If the class was already instantiated, it would be much more complex. It will be instantiated when MyWin needs it to be.

Now lazy rendering is a different topic. Anything that uses CardLayout is the only way to do lazy rendering currently.