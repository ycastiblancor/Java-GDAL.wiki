GDAL (Geospatial Data Abstraction Library) es una librería creada por [OSGeo project](https://www.gdal.org/), que permite editar, crear y transformar datos geoespaciales ráster y vectoriales. Esta librería está liberada bajo la licencia [X/MIT](https://es.wikipedia.org/wiki/Licencia_MIT) de OSGeo

Contiene una gran variedad de líneas de comandos (CLI) para el procesamiento de datos geográficos.

Integrar esta librería en una aplicación en Java, si bien puede ser algo sencillo, hay algunos elementos a considerar.

***
**ATENCIÓN: Este mini-tutorial está probado y ejecutado bajo el sistema operativo Windows 10.**
***

**Pre-requisitos:**
* Python. Mi versión: versión 3.7 
***

## INSTALAR GDAL

1. En la web de [GISInternals Support Site](http://www.gisinternals.com/release.php). 
Ubicar el más reciente y estable release para gdal. Tener en cuenta el tipo de procesador **(win32/x64)**

1. Una vez elegido el release, de la página resultante, identificar los siguientes ficheros:
    * _Generic installer for the GDAL core components_


    * _Installer for the GDAL python bindings_ (requires to install the GDAL core)

De este último, seleccionar aquel que tiene la version de python que corresponde a nuestra instalación, en mi caso:
	Mi version de python: 3.7
	Mi procesador: x64
	El fichero a elegir: GDAL-2.4.0.win-amd64-py3.7.msi

* Instalar en primera instancia el fichero relacionado con _GDAL core components_.
* Instalar en segunda instancia el fichero _GDAL-2.4.0.win-amd64-py3.7.msi _
* Agregar las variables de entorno
GDAL_DATA
`C:\Program Files\GDAL\gdal-data`
GDAL_DRIVER_PATH 
`C:\Program Files\GDAL\gdalplugins`
Añadir al Path: 	
`C:\Program Files\GDAL`
* Probar en una terminal, la instalación de gdal
`gdalinfo --version`
Esto debe mostrarse como resultado
`GDAL 2.2.3, released 2017/11/20`









