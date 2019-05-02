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

