# Project Integration
Before you can start to build up a new Spatial Viewer Instance, you have to know there are three main components:  
* The **Viewer** is the client component. <br>
It contains the visible part of the Spatial Viewer and communicates with the server via REST interface.  
* The **Spatialstore** is the server component. <br>
It processes the client requests, queries the databases (PostGIS and Triplestore), and generates the return values for the client. For historical reasons the PostGIS Database is part of the Spatialstore and holds all data but triples, pointclouds, and images. 
* The **Triplestore** hold semantic data in the form of Triples. <br>
It is described on Page [[Triplestore]], necessary steps for integration are described below.  

## Data Basis
As a first step you need to process the data. The Spatial Viewer will need the following:  
  1. <a href="#rasteredpcs"> rastered pointclouds in PTG file format</a>,  
  1. <a href="#cubicpanos"> cubic remission panorama images</a>,  
  1. <a href="#cubicpanos"> cubic colored panorama images (optional)</a>,  
  1. <a href="#rasteredpcs"> square floorplan (at least one)</a>,  
  1. <a href="#rasteredpcs"> project file</a>.  

To process your data it is recommended to use the tool IBRManager (https://github.com/spatialhumanities/ibr-manager). The processing steps are described below and visualized in this diagram:  
<a href="images/spatialstore_dataprocessing.png" target="_blank">[[images/spatialstore_dataprocessing.png|width=500px]]</a>  

In the IBRManager choose a process from the Process Selection list. The Info Box on the top describes what the selected process is for. Then, choose a Input File, the path for the Output File and start processing with the Start Button.  
[[images/spatialstore_ibrmanager_eng.png|width=500px]]  

### Processing Steps
<a name="rasteredpcs"/>
#### Rastered Pointclouds (1.)
##### ... from PTG Files  
<table>
  <tr><td width="70">Prozess: </td><td> PTGtoRasterPTG </td></tr>
  <tr><td>Input:    </td><td> PTG (*.PTG)</td></tr>
  <tr><td>Output:   </td><td> RasterPTG (*.PTG)</td></tr>
  <tr><td>Parameter:</td><td> Row Count of the Raster <br>(Raster Height = Image Height for Remission Panorama Image)</td></tr>
</table>
The Input file is a viewpoint based pointcloud from the TLS. In Cyclone it is possible to export it in the binary PTG file format. You can choose multiple Input Files. The Output Files will have the exact names, so you will need another path for the Output (e.g. new subfolder). The Parameter influences the pointcloud rastering and the resolution of the Remission Panorama Image in the next step. It is possible that there is not data for some raster cells. If this happens systematically the panorama image will have black crosshatch lines. Redo this step with different parameter values to avoid this.

##### ... from XYZ Files
<table>
  <tr><td width="70">Process: </td><td> XYZtoRasterPTG </td></tr>
  <tr><td>Input:    </td><td> XYZ (*.XYZ)</td></tr>
  <tr><td>Output:   </td><td> RasterPTG (*.PTG)</td></tr>
  <tr><td>Parameter:</td><td> Row Count of the Raster <br>(Raster Height = Image Height for Remission Panorama Image)</td></tr>
</table>
It is not recommended to use one pointcloud for the whole model. If you still want to do so, this step will create viewpoint based rastered pointclouds for virtual viewpoints. As viewpoint position the first point position in the file is used. If you want to create several viewpoints, change the first point in the file and repeat this step, or create several files with distinct first lines.  
This Process examines which points are visible from the viewpoint and writes only this point to the Output File. The Parameter sets the resolution of the rastering. If the rastering is too dense (high parameter), also invisible points are written to the Output File. In the Remission Panorama Image (next step) your object looks glassy and will show hidden objects (right image below). Also, the measurements in the pointclouds will be faulty. To avoid this effect adapt the parameter iteratively.  
[[images/transparent.png|width=200px]] [[images/transparent_not.png|width=200px]]  

#### Remission Panorama Image
<table>
  <tr><td width="70">Prozedur: </td><td> RasterPTGtoEquirectangular</td></tr>
  <tr><td>Input:    </td><td> RasterPTG (*.PTG)</td></tr>
  <tr><td>Output:   </td><td> Panorama (equirectangular projection) (*.PNG)</td></tr>
  <tr><td>Parameter:</td><td> - </td></tr>
</table>  
This process creates full panorama images (equirectangular projection) from the viewpoint based pointclouds. The grey value of each pixel is derived from the remission value of the laserscan point. Per Input File one Output panorama File is generated with the resolution determined in the previous step. The Output Files of this step are Input Files for the next step.  

<a name="cubicpanos"/>
#### Cubic Panorama Images (2. & 3)
This
