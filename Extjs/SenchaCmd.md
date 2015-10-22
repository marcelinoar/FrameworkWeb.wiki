# El compilador Sencha Cmd
Se encarga de generar una version compacta y solo con las librerias necesarias utilizadas en el proyecto. 

* [http://docs.sencha.com/cmd/5.x/cmd_compiler.html](http://docs.sencha.com/cmd/5.x/cmd_compiler.html)
* [http://docs.sencha.com/cmd/5.x/advanced_cmd/cmd_compiler_reference.html](http://docs.sencha.com/cmd/5.x/advanced_cmd/cmd_compiler_reference.html)

## Como funciona

* Se encarga de optimizar el codigo sencha teniendo en cuenta sus particularidades. Entre otras cosas usa un compilador JS generico como el Closure de google u otro. Se lo puede configurar para eso.

* El compilador asume que hay una clase por archivo. Si una clase de un archivo es necesitada, entonces se incluye el archivo entero con todas sus clases.

* Necesita que los fuentes esten organizados de determinada manera, osea que tengan una estructura. La estructura se puede generar con el mismo compilador (genera un proyecto vacio)

En muchas situaciones es necesario correrlo en el ambiente de desarrollo tambien para que actualice la version en algunos casos. Hay veces donde el codigo no funciona y es por que no se actualiza la version que esta mostrando. Para descartar eso hay que ejecutar el comando:
```
sencha app refresh
```
Se debe ejecutar dentro del directorio del proyecto.

## Para compilar un proyecto
El compilador genera un build de produccion con el codigo comprimido y las librerias utilizadas. Para eso hay que ejecutar el comando:

```
sencha app build

```

