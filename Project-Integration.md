# Project Integration
Before you can start to build up a new Spatial Viewer Instance, you have to know there are three main components:  
* The **Viewer** is the client component. <br>
It contains the visible part of the Spatial Viewer and communicates with the server via REST interface.  
* The **Spatialstore** is the server component. <br>
It processes the client requests, queries the databases (PostGIS and Triplestore), and generates the return values for the client. For historical reasons the PostGIS Database is part of the Spatialstore and holds all data but triples, pointclouds, and images. 
* The **Triplestore** hold semantic data in the form of Triples. <br>
It is described on Page [[Triplestore]].  

This chapter describes <a href="#databasis">what data</a> is needed for project integration, <a href="#processing">how it is processed</a> and <a href="#integration">where to put files</a> to set a new instance of the Spatial Viewer.  


<a name="databasis"/>
## Data Basis
As a first step you need to process the data. The Spatial Viewer will need the following:  
  1. <a href="#rasteredpcs"> rastered pointclouds in PTG file format</a>,  
  1. <a href="#cubicpanos"> cubic remission panorama images</a>,  
  1. <a href="#cubicpanos"> cubic colored panorama images (optional)</a>,  
  1. <a href="#floorplan"> square floorplan (at least one)</a>,  
  1. <a href="#projectfile"> project file</a>.  

<a name="processing"/>
## Processing Steps
To process your data it is recommended to use the tool IBRManager (https://github.com/spatialhumanities/ibr-manager). The processing steps are described below and visualized in this diagram:  
<a href="images/spatialstore_dataprocessing.png" target="_blank">[[images/spatialstore_dataprocessing.png|width=500px]]</a>  

In the IBRManager choose a process from the Process Selection list. The Info Box on the top describes what the selected process is for. Then, choose a Input File, the path for the Output File and start processing with the Start Button.  
[[images/spatialstore_ibrmanager_eng.png|width=500px]]  


<a name="rasteredpcs"/>
### Rastered Pointclouds (1.)
#### ... from PTG Files  
<table>
  <tr><td width="70">Prozess: </td><td> PTGtoRasterPTG </td></tr>
  <tr><td>Input:    </td><td> PTG (*.PTG)</td></tr>
  <tr><td>Output:   </td><td> RasterPTG (*.PTG)</td></tr>
  <tr><td>Parameter:</td><td> Row Count of the Raster <br>(Raster Height = Image Height for Remission Panorama Image)</td></tr>
</table>
The Input file is a viewpoint based pointcloud from the TLS. In Cyclone it is possible to export it in the binary PTG file format. You can choose multiple Input Files. The Output Files will have the exact names, so you will need another path for the Output (e.g. new subfolder). The Parameter influences the pointcloud rastering and the resolution of the Remission Panorama Image in the next step. It is possible that there is not data for some raster cells. If this happens systematically the panorama image will have black crosshatch lines. Redo this step with different parameter values to avoid this.

#### ... from XYZ Files
<table>
  <tr><td width="70">Process: </td><td> XYZtoRasterPTG </td></tr>
  <tr><td>Input:    </td><td> XYZ (*.XYZ)</td></tr>
  <tr><td>Output:   </td><td> RasterPTG (*.PTG)</td></tr>
  <tr><td>Parameter:</td><td> Row Count of the Raster <br>(Raster Height = Image Height for Remission Panorama Image)</td></tr>
</table>
It is not recommended to use one pointcloud for the whole model. If you still want to do so, this step will create viewpoint based rastered pointclouds for virtual viewpoints. As viewpoint position the first point position in the file is used. If you want to create several viewpoints, change the first point in the file and repeat this step, or create several files with distinct first lines.  
This Process examines which points are visible from the viewpoint and writes only this point to the Output File. The Parameter sets the resolution of the rastering. If the rastering is too dense (high parameter), also invisible points are written to the Output File. In the Remission Panorama Image (next step) your object looks glassy and will show hidden objects (right image below). Also, the measurements in the pointclouds will be faulty. To avoid this effect adapt the parameter iteratively.  
[[images/transparent.png|width=200px]] [[images/transparent_not.png|width=200px]]  

### Remission Panorama Image
<table>
  <tr><td width="70">Prozedur: </td><td> RasterPTGtoEquirectangular</td></tr>
  <tr><td>Input:    </td><td> RasterPTG (*.PTG)</td></tr>
  <tr><td>Output:   </td><td> Panorama (equirectangular projection) (*.PNG)</td></tr>
  <tr><td>Parameter:</td><td> - </td></tr>
</table>  
This process creates full panorama images (equirectangular projection) from the viewpoint based pointclouds. The grey value of each pixel is derived from the remission value of the laserscan point. Per Input File one Output panorama File is generated with the resolution determined in the previous step. The Output Files of this step are Input Files for the next step.  

<a name="cubicpanos"/>
### Cubic Panorama Images (2. & 3)
<table>
  <tr><td width="70">Process: </td><td> EquirectangulartoCubic </td></tr>
  <tr><td>Input:    </td><td> Panorama (equirectangular projection) (*.PNG, *.JPG, ...)</td></tr>
  <tr><td>Output:   </td><td> Cubic Panorama Images (*.PNG)</td></tr>
  <tr><td>Parameter:</td><td> Image Size (optional) </td></tr>
</table>  
For this step you need the Remission Panorama Images of the previous step and - if you wish to have more Panorama Images in the viewer, e.g. colored ones - more Full Panorama Images. These can be created in external tools like PTGui from multiple individual images taken from each viewpoint.  
For each input file the process creates six Cubic Panorama Images in the specified size (Parameter = Image Height = Image Width). The Output File names will be extended by a index (0-5). If no parameter was specified the images will be saved in five sizes (128px, 256px, 512px, 1024px, 2048px). The Output File name will contain the resolution.  
The Output File "pano_2_1025.png" is the second image generated from the Input File "pano" with a size of 1024px`x`1024px.  
Per input file up to 30 images will be generated.  


<a name="floorplan"/>
### Floorplan (4.)
In the Map section on the right of Draw and Query Tab a floorplan is displayed. It is recommended to use a (nearly) square floorplan. Otherwise the Spatial Viewer will skew the image.  
You will also need parameters for a transformation from image coordinate system to viewpoint coordinate system. Alternatively, you can use three reference points with known coordinates in image coordinate system and viewpoint coordinate system. The points will be used to calculate transformation parameters on project integration.  
You can also have multiple floorplans. For each one you will need transformation parameters or reference points.  


<a name="projectfile"/>
### Project File (5.)
<table>
  <tr><td width="70">Process: </td><td> CreateProjectXML </td></tr>
  <tr><td>Input:    </td><td> Intermediate ProjectXML(*.XML)</td></tr>
  <tr><td>Output:   </td><td> ProjectXML (*.XML)</td></tr>
  <tr><td>Parameter:</td><td> - </td></tr>
</table>
The Project File will contain all information about transformations, image and pointcloud pathes. To generate the Project File (ProjectXML) in this step, you need to manually generate a shortened Project File (Intermediate ProjectXML).  
This is how the Intermediate ProjectXML looks like once it is ready for the next step:<br>
[(Download or save the file here.)](https://raw.githubusercontent.com/spatialhumanities/spatialviewer/master/docu_code/intermediate.xml)
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<genericviewer version="0.1">
	<spatialcontext>
		<name>Gamma</name>
		<place>i3mainz, C0.04</place>
		<date>2014-07-09</date>
	</spatialcontext>
	<floorplans>
		<floorplan>
			<filename>http://ibr.spatialhumanities.de/pano/gamma/groundplan_BW.png</filename>
			<description>Grundriss</description>
			<transformation params="18.7591844660194,0.499033009708725,-3.57261747572816,0,-0.623546925566348,-18.0482627831715,9.9135430420712,0,0,0,1,0,0,0,0,1"/>
		</floorplan>
		<floorplan>
			<filename>http://ibr.spatialhumanities.de/pano/gamma/groundplan_RGB.png</filename>
			<description>Stadtplan</description>
			<transformation cols="974" rows="883" col1="780" row1="292" col2="351" row2="700" col3="540" row3="104" x1="3446320.2441525795" y1="5541262.935296076" x2="3446242.679555015" y2="5541193.844229261" x3="3446276.1027617264" y3="5541297.868369654"/>
		</floorplan>
	</floorplans>
	<viewpoints>
		<trans id="gamma_01" transl-x="0.0" transl-y="0.0" transl-z="0.0" rot-x="0.0" rot-y="0.0" rot-z="0.0" scale="1.0" />
		<trans id="gamma_02" transl-x="5.205" transl-y="-1.806" transl-z="-0.012" rot-x="0.0033950930007957095" rot-y="0.005432148801273134" rot-z="-2.2633953338638064" scale="1.0" />
		<trans id="gamma_03" transl-x="9.549" transl-y="2.993" transl-z="0.016" rot-x="0.004091725463765978" rot-y="-0.0034717670601650723" rot-z="1.2399168072018116" scale="1.0" />

		<rgbtrans id="gamma_01" transl-x="-0.241309" transl-y="0.135318" transl-z="-0.03152" rot-x="-0.424597" rot-y="-0.592978" rot-z="-3.906047" scale="0.999367" />
		<rgbtrans id="gamma_02" transl-x="-0.046508" transl-y="0.055169" transl-z="0.005956" rot-x="-0.045037" rot-y="0.329797" rot-z="184.107923" scale="0.999767" />
		<rgbtrans id="gamma_03" transl-x="-0.003409" transl-y="0.016554" transl-z="-0.027971" rot-x="-0.539482" rot-y="-0.526131" rot-z="164.397524" scale="1.000118" />

		<name>$</name>
		<ptgfile>$.PTG</ptgfile>

		<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_0</remimg>
		<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_1</remimg>
		<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_2</remimg>
		<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_3</remimg>
		<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_4</remimg>
		<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_5</remimg>

		<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_0</rgbimg>
		<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_1</rgbimg>
		<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_2</rgbimg>
		<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_3</rgbimg>
		<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_4</rgbimg>
		<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_5</rgbimg>
	</viewpoints>
</genericviewer>
```
You can use the file above as a template and substitute the values.  
The main XML tag `<genericviewer>` contains three sublevels, that need to be filled with data:

#### Level `<spatialcontext>`
This is a simple one. Fill `<name>`, `<place>` and `<date>` with appropriate values. 

#### Level `<floorplans>`
For the `<floorplan>` substitute the file path in `<filename>` with the filepath to your floorplan image and add a name for it in `<description>`.  
Later, we want the viewpoint positions displayed in the Map, so we have to add `<transformation>` parameters. If you already know the 16 transformation parameters, simply substitute the values for the `params` attribute. It is also possible to use three reference points (e.g. the corners of the floorplans or viewpoint positions). The parameters will then be calculated automatically when the Project File is uploaded. To do so, you need coordinates of three reference points in image coordinate system and the viewpoint coordinate system. Then, follow the schema in the second `<floorplan>` example ("Stadtplan"). The attributes `cols` and `rows` represent the width and height of your image. `col1` and `row1` hold the image coordinates of the first reference point. `x1` and `y1` hold the coordinates of the first point in the viewpoint coordinate system. Fill in the values for two other points.  
[[images/floorplan1.png|width=200px]] [[images/floorplan2.png|width=200px]] [[images/floorplan3.png|width=200px]]

#### Level `<viewpoints>`
This level holds the transformation between viewpoints and panoramas, determines viewpoint names, and connects cubic panorama images with viewpoints.  

The `<trans>` tags contain **transformations between viewpoints**. (In the example, the transformation in the first viewpoint (`gamma_01`), so this viewpoint is the origin of the coordinate system.) The parameters can be extracted from the Cyclone Report ("Cyclone Registration Diagnostics") with the IBRManager:
<table>
  <tr><td width="70">Prozedur: </td><td> CycloneToIntermediateXML</td></tr>
  <tr><td>Input:    </td><td> Cyclone Report ("Cyclone Registration Diagnostics") (*.TXT)</td></tr>
  <tr><td>Output:   </td><td> Textdatei mit XML-Elementen (*.TXT) </td></tr>
  <tr><td>Parameter:</td><td> - </td></tr>
</table>  
This process extracts the Transformation Parameters for the viewpoints from a Cyclone Report File. You will find this in the Registration window of Cyclone under "Registration >> Show Diagnostics...". In Cyclone, save it as TXT file to use it as Input File for this process.  
The output of the process will look like this:  
```xml
<trans id="Gamma_01" transl-x="0.0" transl-y="0.0" transl-z="0.0" rot-x="0.0" rot-y="0.0" rot-z="0.0" scale="1.0" />
<trans id="Gamma_02" transl-x="5.205" transl-y="-1.806" transl-z="-0.012" rot-x="0.0033950930007957095" rot-y="0.005432148801273134" rot-z="-2.2633953338638064" scale="1.0" />
<trans id="Gamma_03" transl-x="9.549" transl-y="2.993" transl-z="0.016" rot-x="0.004091725463765978" rot-y="-0.0034717670601650723" rot-z="1.2399168072018116" scale="1.0" />
```  

The `<rgbtrans>` tags hold the **transformation parameters** between any other **panorama** and the remission panorama for each viewpoint. To reference the panorama images to each other, we used the PanoGL, a tool also developed at i3mainz. PanoGL will create a XML project file. This can be used as Input File in the IBRManager to extract the transformation parameters.  
<table>
  <tr><td width="70">Prozedur: </td><td> PanoGLToIntermediateXML</td></tr>
  <tr><td>Input:    </td><td> PanoGL project file (*.TXT)</td></tr>
  <tr><td>Output:   </td><td> TXT file with XML elements (rgbtrans.txt)</td></tr>
  <tr><td>Parameter:</td><td> - </td></tr>
</table>
You can use PanoGL project files of all viewpoints as Input at once. The Output File will look like this:  
```xml
<rgbtrans id="01-0" transl-x="-0.241309" transl-y="0.135318" transl-z="-0.03152" rot-x="-0.424597" rot-y="-0.592978" rot-z="-3.906047" scale="0.999367" />
<rgbtrans id="02-0" transl-x="-0.046508" transl-y="0.055169" transl-z="0.005956" rot-x="-0.045037" rot-y="0.329797" rot-z="184.107923" scale="0.999767" />
<rgbtrans id="03-0" transl-x="-0.003409" transl-y="0.016554" transl-z="-0.027971" rot-x="-0.539482" rot-y="-0.526131" rot-z="164.397524" scale="1.000118" />
```
In this example we need to substitute the values for the `id` attribute with the right viewpoint ids that we used before (in the `<trans>` tags). Otherwise the transformation between the panoramas will not work. Done so, add the lines to your Intermediate ProjectXML.  

As a next step we will set the **viewpoint names** in the `<name>` tags. In the example we use a really lazy way: The name of a viewpoint is equal to the id. This is what `<name>$</name>` will do. We can also set up the names manually. Instead of `<name>$</name>` you can write like this for every viewpoint to change the displayed name in the Spatial Viewer:
```xml
<name id="gamma_01">Gamma VP01</name>
<name id="gamma_02">Gamma VP02</name>
<name id="gamma_03">Gamma VP03</name>
```  

The `<ptgfile>` tags will connect the **pointcloud files** (*.PTG) with the viewpoints. Again, we can use a short form like in the example `<ptgfile>$.PTG</ptgfile>` where the `$` will be replaced by viewpoint id. In some cases this will work out, but you can also use the extended version:  
```xml
<ptgfile id="gamma_01">gamma_pc_01.PTG</ptgfile>
<ptgfile id="gamma_02">gamma_pc_02.PTG</ptgfile>
<ptgfile id="gamma_03">gamma_pc_03.PTG</ptgfile>
```
Don't forget to use the right paths to the pointcloud files!  

The last two blocks in this file will connect the **cubic panorama images** to the viewpoints. The tag `<remimg>` specifies the paths to the Remission Panorama Images, while `<rgbimg>` holds the paths to the other Panorama Images (mostly colored rgb images).  
The easiest way is to set up all images for all viewpoints manually:
```xml
<remimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rem/gamma_01_0</remimg>
<remimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rem/gamma_01_1</remimg>
<remimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rem/gamma_01_2</remimg>
<remimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rem/gamma_01_3</remimg>
<remimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rem/gamma_01_4</remimg>
<remimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rem/gamma_01_5</remimg>

<rgbimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rgb/gamma_01_0</rgbimg>
<rgbimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rgb/gamma_01_1</rgbimg>
<rgbimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rgb/gamma_01_2</rgbimg>
<rgbimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rgb/gamma_01_3</rgbimg>
<rgbimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rgb/gamma_01_4</rgbimg>
<rgbimg id="gamma01">http://ibr.spatialhumanities.de/pano/gamma/rgb/gamma_01_5</rgbimg>
```
The file paths do not contain the full file names (remember, it was generated by IBRManager and should be sthg. like "gamma_01_0_1024.png"). The Spatial Viewer will automatically complete the file names when it looks for the images.  
Yes, this is only one viewpoint and this will be a lot of work and text if you have many viewpoints. For three viewpoints this makes (3 viewpoints x 6 images x 2 panoramas =) 60 lines. Of course, there is are ways to shorten this (as the example shows). Again, we can use the `$` sign as a placeholder for the id. This is what the example does:  
```xml
<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_0</remimg>
<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_1</remimg>
<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_2</remimg>
<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_3</remimg>
<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_4</remimg>
<remimg>http://ibr.spatialhumanities.de/pano/gamma/rem/$_5</remimg>

<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_0</rgbimg>
<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_1</rgbimg>
<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_2</rgbimg>
<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_3</rgbimg>
<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_4</rgbimg>
<rgbimg>http://ibr.spatialhumanities.de/pano/gamma/rgb/$_5</rgbimg>
```
Another way to shorten this is including another attribute `pano="cubic"`. Now the file paths will be extended by `_0`, `_1`, `_2`, ... . This way we only need to determine the path of the panorama images once per viewpoint:
```xml
<remimg id="gamma01" pano="cubic">http://ibr.spatialhumanities.de/pano/gamma/rem/gamma_01</remimg>
<remimg id="gamma02" pano="cubic">http://ibr.spatialhumanities.de/pano/gamma/rem/gamma_02</remimg>
<remimg id="gamma03" pano="cubic">http://ibr.spatialhumanities.de/pano/gamma/rem/gamma_03</remimg>

<rgbimg id="gamma01" pano="cubic">http://ibr.spatialhumanities.de/pano/gamma/rgb/gamma_01</rgbimg>
<rgbimg id="gamma02" pano="cubic">http://ibr.spatialhumanities.de/pano/gamma/rgb/gamma_02</rgbimg>
<rgbimg id="gamma03" pano="cubic">http://ibr.spatialhumanities.de/pano/gamma/rgb/gamma_03</rgbimg>
```
Using both shorteners at once we are down to 2 lines (instead of 60 lines!):
```xml
<remimg pano="cubic">http://ibr.spatialhumanities.de/pano/gamma/rem/$</remimg>
<rgbimg pano="cubic">http://ibr.spatialhumanities.de/pano/gamma/rgb/$</rgbimg>
```
**Remeber:** This short short form is only possible if the image file paths contain the viewpoint id and end with an index (`_0`, `_1`, `_2`,...).  
_______________________________________
Done? Now use IBRManager to create the ProjectXML from the Intermediate ProjectXML as described above!  
Your ProjectXML should look similar to <a href="https://github.com/spatialhumanities/spatialviewer/blob/master/docu_code/ProjectXML.xml" target="_blank">this</a> now.
_______________________________________

## Triplestore
For a new instance of the Spatial Viewer you will need to install OpenRDF Sesame (http://rdf4j.org/) on your server.  
After you developed a vocabulary according to the guidelines described in [[Triplestore Vocabulary|Triplestore#vocabulary]], go  to the [[Sesame Workbench|Triplestore#sesame-workbench]] and add your vocabulary to a new repository.


<a name="integration"/>
## Project Integration
### Component Integration
As a basis you need to put the client and server components to the server. Before, some changes are necessary:  

#### Spatialstore
You need to create a PostGIS database first. No need to create tables.  
In the code for the server component Spatialstore some configurations have to be changed for your project. Find the file 
`config.properties` and set the values for the pointcloud path (`pointcloudpath`). `screenshotpath` is the path where the feature screenshots will be saved. Insert the database connection parameters (`db_*`) and the URLs in the following block (`gv_*`). The last block contains the Triplestore Information, so insert URLs for Sesame, Workbench, and the repository name this Spatial Viewer instance should use.
```properties
pointcloudpath=/tmp/pc/
screenshotpath=/tmp/screenshot/

db_host=localhost
db_port=5432
db_database=fubar_db
db_user=fubar_user
db_password=fubar_pw

gv_host=http://ibr.spatialhumanities.de
gv_viewer=http://ibr.spatialhumanities.de/spatialviewer
gv_rest=http://ibr.spatialhumanities.de/spatialstore_foo/rest
gv_openid=http://ibr.spatialhumanities.de/spatialstore_foo/openid
gv_viewerjsp=http://ibr.spatialhumanities.de/spatialviewerviewer/index.jsp

ts_sesame=http://ibr.spatialhumanities.de/openrdf-sesame/
ts_workbench=http://ibr.spatialhumanities.de/openrdf-workbench/
rep_id=fubar_repo
```
Almost done: Build the project, rename the `war` file (`ibr-0.7.war` to whatever your Spatialstore's name shall be and what you used in the `config.properties`, e.g. `spatialstore_foo`) and deploy it on the server.  
Now, also the REST interface is available.

#### Viewer
Move the Viewer component to your server. But before, find the file `communicator.js` and substitute the URLs with your new URLs depending on the name of your spatialstore and where you will put the Viewer component.
```js
GV.Config.SpatialcontextID = "gamma"; // Spatialcontext ID, only necessary if theres >1 Spatialcontexts in the DB. Otherwise delete this line
GV.Config.basicURL = "http://ibr.spatialhumanities.de/"; // some basic URL (optional)
GV.Config.viewer = GV.Config.basicURL + "/spatialviewer/"; // URL of the Viewer
GV.Config.spatialstore = GV.Config.basicURL + "spatialstore_foo/"; // URL of the Spatialstore
```
If Issue #5 was not solved yet, it is recommended (not necessary) to substitute the right values in the `metadata.js`:
```js
this.date = "2013-05-24";
this.coordinate = "50° 6′ 40″ N, 7° 43′ 17″ E";
this.coordsystem = "WGS84";
this.workbench = "http://ibr.spatialhumanities.de/openrdf-workbench/"; // URL for your Sesame Workbench
this.repository = "fubar_repo"; // name of the Triplestore Repository
```

### Data Integration
* Move the **Floorplan**(s) to the path(s) you used in the `<floorplan>` tag(s) of the ProjectXML.  
* Move the **Processed Pointclouds** in PTG file format to the path you used in the `<pgtfile>` tag of the ProjectXML.  
* Move the **Cubic Panorama Images** to the paths you used in the `<remimg>` and `<rgbimg>` tags of the ProjectXML.  
* Create a new **Triplestore Repository** and add the **Vocabulary**.
* Upload the **Project File (ProjectXML)**.  

### Project File Integration
The ProjectXML will be sent to the server using th eREST interface and a POST request.  
The REST interface is available when your Spatialstore was deployed on the server, e.g. on `http://ibr.spatialhumanities.de/spatialstore_foo/rest`.  
For the POST request you can use a browser addon like RESTClient for Firefox. In the body add the parameter `projectXML` with the full ProjectXML as value:  
[[images/restclient.png]]


<a href="#">back to top</a>  