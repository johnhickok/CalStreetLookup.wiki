<p>
<img src="img/osgeo4w1.png" alt="The OSGEO4W shell">
</p>
<p>
The OSGeo4W shell provides an environment for MS Windows to use the Open Source Geospatial Ecosystem without interfering the environments that come with Esri's ArcGIS Desktop and ArcGIS Pro environments. This shell provides a wealth of geoprocessing tools, including the <a href="https://pcjericks.github.io/py-gdalogr-cookbook/">ogr</a> and <a href="http://initd.org/psycopg/docs/index.html">psycopg2</a> Python libraries.
</p>
<p>
OpenStreetMap (OSM) data is maintained by people all over the world speaking different languages using keyboards with different character sets. Merely setting Postgres your database with Latin or other character sets isn't enough to prevent your PostGIS scripts from crashing, so convert_utf8.py was created to force street names into UTF-8 versions of street names that any geocoding engines can work with. The script convert_utf8.py uses the <a href="https://pypi.org/project/Unidecode/">Unidecode</a> Python library, and you will need to install it into your OSGEO4W environment. Simply open the OSGeo4W shell and enter the text below.
</p>
<pre>
python -m pip install Unidecode
</pre>
<p>
If your workplace security settings block pip from accessing the web, downloading the Python wheel file usually works.
</p>
<p>
Mac and Linux users have it easier, since they typically run Esri products on a virtual machine if at all.
</p>
