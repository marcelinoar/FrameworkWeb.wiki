# Como crear una grilla con campos agrupados

En la grilla hay que poner esto:

```
    features: [{
        ftype: 'grouping',
        groupHeaderTpl: '{columnName}: {name} ({rows.length} Item{[values.rows.length > 1 ? "s" : ""]})',
        hideGroupedHeader: true,
        startCollapsed: true
    }],
```

y el store tiene que tener seteada la columna con la que se va a agrupar. Se puede hacer en la definicion o por programa:

```
rec.permisos().setGroupField ('nombreGrupo');
```

Igualmente, por lo menos haciendolo por codigo no queda bien a la vista el agrupamiento. La altura de las filas queda muy chica