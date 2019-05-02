# Transformar shapefile a geojson con GDAL y Java

Dependiendo de las necesidades particulares de cada proyecto, en caso de realizar una transformación de ficheros shapefile (.shp) a ficheros .geojson, podemos recurrir a dos métodos basados en los [utilities](https://www.gdal.org/gdal_utilities.html) de GDAL :

1. Directamente en consola.
2. A través de una aplicación Java.

**Pre-requisito:**
Instalar [GDAL](https://github.com/ycastiblancor/Java-GDAL/wiki/Instalar-GDAL--(Windows-10))
***

## Directamente en consola

Es tan sencillo como ejecutar una consola de GDAL, agregar las siguiente línea y ejecutar:

`> ogr2ogr -f "destination file_format" "destination_data" "source_data"`

Más concretamente:

`>ogr2ogr -f "GeoJSON" "C:\[rutaFicheroGeoJSOn]\[fichero].geojson" "C:\[rutaFicheroGeoJSOn]\[fichero].shp"`

ver más opciones [aquí](https://morphocode.com/using-ogr2ogr-convert-data-formats-geojson-postgis-esri-geodatabase-shapefiles/)


## A través de una aplicación Java.
**ATENCION**: Hacer tutorial de integración GDAL-JAVA previamente ([ver tutorial](https://github.com/ycastiblancor/Java-GDAL/wiki/Integrar-GDAL-con-Java-(Eclipse)))

1. Agregar al proyecto Java la clase ogr2ogr disponible en este [enlace](https://github.com/nasa/World-Wind-Java/blob/master/GDAL/GDAL-1.7.2/swig/java/apps/ogr2ogr.java)

2. Usar el dataset disponible [aquí](https://github.com/ycastiblancor/Java-GDAL/tree/master/dataset/CARTOCIUDAD_CALLEJERO_LAS_PALMAS)

3. Crear y ejecutar clase de prueba: [test2.java](https://github.com/ycastiblancor/Java-GDAL/blob/master/src/test2.java)


***