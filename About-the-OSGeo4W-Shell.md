<p>
<img src="img/osgeo4w1.png" alt="The OSGEO4W shell">
</p>
<p>
The OSGeo4W shell provides an environment for MS Windows to use the Open Source Geospatial Ecosystem without interfering with Esri's ArcGIS Desktop and ArcGIS Pro. This shell provides a wealth of geoprocessing tools, including the <a href="https://pcjericks.github.io/py-gdalogr-cookbook/">ogr</a> and <a href="http://initd.org/psycopg/docs/index.html">psycopg2</a> Python libraries.
</p>
<p>
OpenStreetMap (OSM) data is maintained by people around the world, speaking different languages, and using keyboards with different character sets. Setting up your Postgres database with Latin or other character sets isn't enough to prevent your PostGIS scripts from crashing, so convert_utf8.py was created. The script convert_utf8.py uses the <a href="https://pypi.org/project/Unidecode/">Unidecode</a> Python library to transliterate OSM street names to UTF-8, and you will need to install it. Open the OSGeo4W shell and enter the text below.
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
