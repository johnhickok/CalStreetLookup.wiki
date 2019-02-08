A Few Brief File Descriptions

Here are a few brief file descriptions of the scripts in this repository . It is best that you open a Windows CMD shell and navigate to the folder these scripts are in. Before running <b>run_this_batch.bat</b>,  you'll want test/debug each of the Python scripts in IDLE or similar to make sure the scripts match your PC settings.
<p>
<ul>
<li><b>run_this_batch.bat</b> runs everything, switching the Windows CMD Console to the OSGEO4W environment when needed.</li>
</ul>
<ul type="circle">
<li><b>extract_roads.py</b> extracts the shapefiles with 'road' in the name from the zip archives you downloaded from GeoFabrik, then renames the shapefiles with the regional filename prefixes.</li>
<li><b>shp2csv.py</b> converts shapefiles to CSV files. More information on the libraries used can be found in the <a href="https://pcjericks.github.io/py-gdalogr-cookbook">Python GDAL/OGR Cookbook</a>.</li>
<li><b>convert_utf8.py</b> removes non-UTF-8 characters via the <a href="https://pypi.org/project/Unidecode/">Unidecode</a> library. OpenStreetMap (OSM) data is maintained by people all over the world speaking different languages using keyboards with different character sets. Converting everything to UTF-8 characters ensures PostGIS runs smoothly.</li>
<li><b>csv2postgres.py</b> loads your UTF-8 compliant CSVs into Postgres tables, using <a href="https://www.gdal.org/ogr2ogr.html">ogr2ogr</a>.</li>
<li><b>merge_join.py</b> uses the <a href="http://initd.org/psycopg/">Psycopg</a> Python library to talk to PostGIS. Conveniently, this library is included in your OSGeo4W environment. This script merges regional PostGIS tables into one, cleans out overlapping features, spatially joins statewide ZIP Code polygon information to OSM road features, drops unneeded temporary tables, then exports the final list into a file streetz.csv.</li>
<li><b>make_sqlite_db.py</b> creates a SQLite database streetz.db with an indexed table from streets.csv.</li>
</ul>
</p>
<p>
<ul>
<li><b>streetzip.py</b> is not part of <i>run_this_batch.bat</i>, but is used for taking user input for ZIP Code, street name, or Postal city, querying SQLite database streetz.db, outputting street names in alphabetical order into a text file, which it opens. You can use this script to test your results.</li>
</ul>
</p>