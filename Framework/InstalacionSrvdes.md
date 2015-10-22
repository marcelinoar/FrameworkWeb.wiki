# Instalacion Srvdes

## Software a instalar

* apache2 (httpd*2.2.27.tar.gz)
* php (php*5.5.15.tar.gz)
* samba
* sshd
* java jre
* sencha Cmd (sencha_cmd.zip)
* oracle client
* apr*1.5.1.tar.gz       
* pcre*8.35.tar.gz
* apr*util*1.5.3.tar.gz  
* libxml2*2.9.1.tar.gz   
* flex*2.5.39.tar.gz     
* openssl*1.0.1h.tar.gz  
* ruby
* sqlplus

## Instalacion
Copiar todos los fuentes a /usr/src. Realizar la instalacion con root.

## Pasos
1. apt-get
```
	apt-get update
	apt-get install gcc g++ make bc autoconf perl sshd
	apt-get install openjdk-7-jre
	apt-get install ruby
```

1. apache2
```
	tar -xf httpd-2.2.27.tar.gz
	cd httpd-2.2.27
	./configure --prefix=/usr/local/apache2 --enable-so
	make
	make install
```
* Crear el directorio /des/www
* Editar el archivo /usr/local/apache2/conf/httpd.conf y setear las siguientes directivas:

1. libxml2
```
	tar -xf libxml2-2.9.1.tar.gz
	cd libxml2-2.9.1
	./configure
	make
	make install
```

1. openssl
```
	tar -xf openssl-1.0.1h.tar.gz
	cd openssl-1.0.1h
	./config
	make
	make install
```	
1. apr
```
	tar -xf apr-1.5.1.tar.gz
	cd apr-1.5.1
	./configure
	make
	make install
```

1. apr-util
```
	tar -xf apr-util-1.5.3.tar.gz
	cd apr-util-1.5.3
	./configure
	make
	make install
```

1. pcre
```
	tar -xf pcre-8.35.tar.gz
	cd pcre-8.35
	./configure
	make
	make install
```

1. flex
```
	tar -xf flex-2.5.39.tar.gz
	cd flex-2.5.39
	./configure
	make
	make install
```

1. oracle client
* Hay que instalar las herramientas clientes de oracle. Descargar [aqui](http://www.oracle.com/technetwork/articles/technote-php-instant-084410.html)
* Entrar a la pagina de oracle y descargar los rpms de los paquetes 
	* oracle instant client basic
	* oracle instant client devel
		
* Copiar los siguientes archivos dentro de una carpeta vacia:
	* oracle-instantclient12.1-basiclite-12.1.0.1.0-1.i386.rpm
	* oracle-instantclient12.1-devel-12.1.0.1.0-1.i386.rpm

* Instalarlos usando alien		
```	
	apt-get install alien
	alien -i oracle-instantclient12.1-basiclite-12.1.0.1.0-1.i386.rpm
	alien -i oracle-instantclient12.1-devel-12.1.0.1.0-1.i386.rpm
```

1. sqlplus
* Descargar el instalador .rpm de SQLPlus de la pagina de Oracle.
* Instalarlo usando alien
* Setear la siguientes variable de entorno:
```	
		LD_LIBRARY_PATH=/usr/lib/oracle/12.1/client/lib;
		export LD_LIBRARY;
```	
* Probar conectar a la db con sqlplus
	
	
1. php
```
	tar -xf php-5.5.15.tar.gz	
	cd php-5.5.15
	./configure --enable-cli --with-apxs2=/usr/local/apache2/bin/apxs --with-openssl=/usr/local/ssl --enable-soap --with-oci8=shared,instantclient,/usr/lib/oracle/12.1/client/lib 
	make
	make install
```

* Copiar el archivo php.ini a /usr/local/lib
	