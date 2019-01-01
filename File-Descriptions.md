A Few Brief File Descriptions

Here are a few brief file descriptions. It is best that you open a Windows CMD shell and navigate to the folder these scripts are in. You'll want to copy/paste line per line from the batch files into your CMD shell first to make sure everything is running.
<p>
<ul>
<li><b>process_1.bat</b> uses the scripts below to convert roads shapefiles to CSV. When done, close the CMD shell.</li>
</ul>
<ul type="circle">
<li><b>extract_roads.py</b> extracts the shapefiles with 'road' in the name, then renames the files for Northern Calfiornia ('norcal') and Southern California ('socal') regions.</li>
<li><b>shp2csv.py</b> converts shapefiles to CSV files. More information on the libraries used can be found in the <a href="https://pcjericks.github.io/py-gdalogr-cookbook">Python GDAL/OGR Cookbook</a>.</li>
</ul>
</p>
<p>
<ul>
<li><b>process_2.bat</b> - You'll want to open a new shell like you did above, then navigate to the same folder like you did above before running this batch file.</li>
</ul>
<ul type="circle">
<li><b>convert_utf8.py</b> removes non-UTF-8 characters via the <a href="https://pypi.org/project/Unidecode/">Unidecode</a> library. OpenStreetMap (OSM) data is maintained by people all over the world speaking different languages using keyboards with different character sets. Converting everything to UTF-8 characters ensures PostGIS runs smoothly.</li>
<li><b><a href="https://www.gdal.org/ogr2ogr.html">ogr2ogr</a></b> - The next step in this process uses ogr2ogr statements in this batch file on the command line to load your UTF-8 CSVs into PostGIS as tables for norcal and socal regions.</li>
<li><b>merge_join.py</b> Python script uses the <a href="http://initd.org/psycopg/">Psycopg</a> Python library to talk to PostGIS. Conveniently, this library is included in your OSGeo4W environment. This script merges norcal and socal PostGIS tables into one, cleans out overlapping features, spatially joins statewide ZIP Code polygon information to OSM road features, drops unneeded temporary tables, then exports the final list into a file streetz.csv.</li>
<li><b>make_sqlite_db.py</b> Python script creates a SQLite database with an indexed table from streets.csv.</li>
<li><b>streetzip.py</b> Python script that takes user input for ZIP Code, street name, or Postal city, outputs street names in alphabetical order into a text file, then opens it.</li>
</ul>
</p>