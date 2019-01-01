<p>
It's possible that tools like <a href="https://www.pgadmin.org/">pgAdmin</a> may be a little new to you, so this page was created. PG Admin is a GUI-driven tool meant for making administrating your PostGreSQL environment easy. Though the pgAdmin project has its own site, it's typically included with your PostgreSQL + PostGIS download. Hopefully you wrote down the password you created when you installed PostgreSQL, so use it now.
</p>
<p>
<img src="img/pgadmin1.png" alt="Welcome to PG Admin">
</p>
<p>
Next, right-click to create a new database. In this example, the new database is named <b>calstreets</b>.
</p>
<table>
<tr>
<td>
<img src="img/pgadmin2.png" alt="Create a new database">
</td>
<td>
<img src="img/pgadmin3.png" alt="Your new database name">
</td>
</tr>
</table>
<p>
Select your new database, then in the <b>Tools</b> menu, select the <b>Query Tool</b>.
</p>
<table>
<tr>
<td>
<img src="img/pgadmin4.png" alt="Query Tool">
</td>
</tr>
</table>
<p>
This last step is needed to spatially enable your database. This step is needed for PostGIS' wide array of geospatial tools to work with your data in this database. Use the tool that looks like a lightning bolt to run the query.
</p>
<table>
<tr>
<td>
<img src="img/pgadmin5.png" alt="CREATE EXTENSION postgis;">
</td>
</tr>
</table>
<p>
That's about it!
</p>