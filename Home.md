# Integrar GDAL con Java (Eclipse)

GDAL (Geospatial Data Abstraction Library) es una librería creada por OSGEO project (https://www.gdal.org/), que permite editar, crear y transformar datos geoespaciales ráster y vectoriales. Esta librería está liberada bajo la licencia X/MIT https://es.wikipedia.org/wiki/Licencia_MIT de OSGeo-
Contiene una gran variedad de líneas de comandos (CLI) para el procesamiento de datos geográficos.

Integrar esta librería en una aplicación en Java, si bien puede ser algo sencillo, hay algunos elementos a considerar.
***
**ATENCIÓN: Este mini-tutorial está probado y ejecutado bajo el sistema operativo Windows 10.**
***

**Pre-requisitos:**
* Python. Mi versión: versión 3.7 
* JDK. Mi versión: jdk1.8.0_191
* Eclipse. Mi versión: 2019-03 (4.11.0)
* Instalar [GDAL](https://github.com/ycastiblancor/Java-GDAL/wiki/Instalar-GDAL--(Windows-10)) 
***

# Vincular GDAL con Java
Basándome en esta [publicación](https://gis.stackexchange.com/questions/287028/how-to-set-up-gdal-java-bindings-for-windows-with-osgeo4w), resumo lo siguiente:

1. Copiar y pegar los siguientes dll:
 * gdalconstjni.dll
 * gdaljni.dll
 * ogrjni.dll
 * osrjni.dll

Ubicadas en: 
`C:\[Directorio GDAL]\GDAL`

Al directorio bin del JDK y el JRE respectivamente:
*   `C:\[Directorio JDK]\Java\jdk1.8.0_171\bin`		`
*   `C:\[Directorio JDK]\Java\jre1.8.0_191\bin`
	
2. En el proyecto de Eclipse:
Una vez creado el proyecto en el IDE Eclipse.

* Agregar al JAVA BUILD PATH

   *El fichero gdal.jar (Add External JARs) 
   `C:\[Directorio GDAL]\GDAL\java`
     
   *El directorio que contiene los dll copiados en el paso 1.(Add External Class Folder)
   `C:\Program Files\GDAL`

   <img src="https://github.com/ycastiblancor/Java-GDAL/blob/master/images/Eclipse1.PNG" alt="alt text" width="600" height="400">
		
3. Probar el siguiente ejemplo:

Descargar la clase de gdalinfo [aquí](https://github.com/nasa/World-Wind-Java/blob/master/GDAL/GDAL-1.7.2/swig/java/apps/gdalinfo.java)

Resultado:
   <img src="https://github.com/ycastiblancor/Java-GDAL/blob/master/images/gdalInfo.PNG" alt="alt text" width="600" height="400">

4. Transformar .shp a .geojson con GDAL y Java

Cuando es necesario realizar una transformación de ficheros shapefiles (.shp) a ficheros geojson, podemos recurrir a dos 


	2.4 para las transformaciones, agregar esta clase al proyecto: ogr2ogr
		https://github.com/nasa/World-Wind-Java/blob/master/GDAL/GDAL-1.7.2/swig/java/apps/ogr2ogr.java	
		
	2.5 probar con otra clase lineas de comando GDAL para transformacion de información_

		COMANDO GDAL DE TRANSFORMACIÓN EN CONSOLA:
			ogr2ogr -f GeoJSON -t_srs crs:84 [name].geojson [name].shp
		
		CLASE DE PRUEBA DESDE JAVA
		
		import org.gdal.gdal.Dataset;
		import org.gdal.gdal.gdal;
		import org.gdal.*;

		public class test2 {
			
			public static void main(String[] args)
			{
				/**
				*  Comando de terminal para GDAL: Transformación de un shapefile a geopackage
						ogr2ogr -f GPKG outp_gpkg.gpkg India_raods.shp
				*/
		String[] cmd = {"-t_srs", "CRS:84", "-f", "GPKG","C:\\pruebas\\manzanaGeoPackage.gpkg","C:\\pruebas\\MANZANA.shp"};
		ogr2ogr.main(cmd);
		System.out.println("Test2 DONE");
			}
			
			
		}





