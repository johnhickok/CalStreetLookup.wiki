This is for people who are just a little green with PostGIS.

Your <a href="http://www.arcgis.com/home/item.html?id=8d2012a2016e484dafaac0451f9aea24">ZIP Codes</a> file you downloaded from Esri looks like this (about 320 MB or so).

<pre>
USA_Zip_Code_Boundaries.lpk
</pre>

If you have Esri software, it's easy to extract a file geodatabase from this layer package. If your employer purchased ArcGIS, you can easily, legally install and run ArcGIS Pro at home. Use your ArcGIS Online credentials for activating ArcGIS Pro. Consult your employer's tech support.

If you don't have access to ArcGIS, use <a href="https://www.7-zip.org/">7zip</a> to open the *.lpk file just like you would any *.zip archive and extract a folder v104. This folder contains the file geodatabase you need.

In this example, we are assuming you created a file geodatabase named '<b>usa_zipcodes.gdb</b>' with a feature class named '<b>usa_zip_poly</b>'. Open the OSGeo4W shell, navigate to the folder your file geodatabase is in, then adapt the line below before copy/pasting it into the OSGeo4W shell. This is the fastest way to import GIS files into PostGIS.

<pre>
ogr2ogr -f "PostgreSQL" PG:"host=localhost port=5432 dbname=calstreets user=<b><i>your login</i></b> password=<b><i>your password</i></b>" -s_srs EPSG:4326 -t_srs EPSG:4326 <b>usa_zipcodes.gdb</b> -sql "SELECT ZIP_CODE, PO_NAME, STATE FROM <b>usa_zip_poly</b> AS USA_ZIP_POLY" -overwrite -progress --config PG_USE_COPY YES -nlt MULTIPOLYGON
</pre>
<p>
Again, this example assumes your database is named calstreets.
</p>