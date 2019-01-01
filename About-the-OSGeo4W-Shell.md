<p>
Desktop GIS software usually comes with powerful sets of tools you can use for automating your geoprocessing. For Windows users who use ArcGIS Desktop, ArcGIS Pro, and QGIS on the same PC, you know you need to coordinate your Python environments. The table below provides an illustration.
</p>
<p>
Sadly, not all Python packages play nicely together!
</p>
<table>
<tbody>
<tr>
<th><b>Desktop Installation</b></th>
<th><b>Python Version</b></th>
<th><b>Remarks</b></th>
</tr>
<tr>
<td>ArcGIS Desktop</td>
<td>2.x</td>
<td>This is typically the default when you run your scripts in the Windows CMD console.</td>
</tr>
<tr>
<td>ArcGIS Pro</td>
<td>3.x</td>
<td>The easiest way?
<ul>
<li>In Windows Explorer, right-click your script and select <b>Run with ArcGIS Pro</b>.</li>
<li>Go to the Windows Start Menu, select ArcGIS, then select the <b>Python Command Prompt</b>. Navigate this console window to your folder and run your script.</li>
</ul>
</td>
</tr>
<tr>
<td>QGIS (v. 3.4+)</td>
<td>3.x</td>
<td>Open the <b>OSGeo4W Shell</b>, navigate to your folder, and run your script.
</td>
</tr>
</tbody>
</table>
<p>
The scripts <b>process_1.bat</b> and <b>process_2.bat</b> each have a line of code in them that convert your batch file to an OSGeo4W shell when needed. Since importing external Python libraries into the OSGeo4W shell is a pain with PIP or Conda, it was easier to break the batch files into two processes. Since <b>convert_utf8.py</b> requires using <a href="https://pypi.org/project/pip/">pip</a> to install the <a href="https://pypi.org/project/Unidecode/">Unidecode</a> Python library, <b>process_2.bat</b> runs it in Python 2.x before transforming CMD into an OSGeo4W shell.
</p>
<p>
The way I set these scripts up was the easy way for new users to this kind of scripting. Tech savvy users might consider following some of the steps on <a href="https://trac.osgeo.org/osgeo4w/wiki/ExternalPythonPackages">this page</a>.
</p>
<p>
Mac and Linux users have it easier, since they typically run Esri products on a virtual machine if at all.
</p>

