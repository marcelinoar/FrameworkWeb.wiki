# Funcionalidades del Sistema Base

* El sistema corre sobre un servidor web apache
* Utiliza como servidor de bases de datos Oracle
* Utiliza Extjs version 5 para la front-end
* PHP version 5 para el backend

## Limitaciones de Oracle Express
* Maximo 1 CPU
* Maximo 1Gb de RAM
* Maximo 11 GB de espacio
* Maximo 1 DB

## Procedimiento de Deploy

1. Conectarse por escritorio remoto al servidor oracle e iniciar la DB.
1. comprimir la carpeta sistema del server local
1. Conectarse por scp al serverdes y copiar sistema.tgz 
	* borrar la ultima copia
	* mover la version actual a sistema_old
	* descomprimir el archivo .tgz
	* pisar los parametros (params.php)
1. Hacer un export de los datos locales
	* Guardarlos en un archivo
	* Sacarle las comillas y el nombre de usuario
1. Conectarse al servidor remoto por sql
1. Abrir el archivo con el export y correrlo
1. Conectarse por ssh al server remoto y arrancar apache


