## Functionalities
You can <a href="#drawedit">Draw and Edit</a> features in the Draw Tab of the Spatial Viewer. The  <a href="#filter">Filter</a> and <a href="#annotate">Annotate</a> sections are available in both, Draw Tab and Query Tab. The Menu Tab provides sections for <a href="#settings">Settings</a>, <a href="#export">Export </a>and <a href="#import">Import</a> and the <a href="#login">Login</a>.  

You can also watch the video tutorials to learn the basic functionalities of the Spatial Viewer:  
* <a href="https://www.youtube.com/watch?v=T0QVVwSYFCk" target="_blank">SpatialViewer: Introduction & Basic Functionality</a>  
* <a href="https://www.youtube.com/watch?v=8zwYC_oYxAQ" target="_blank">SpatialViewer: Capturing 3D Data</a>  
* <a href="https://www.youtube.com/watch?v=boracG7utWE" target="_blank">SpatialViewer: Annotating & Working with Semantic Data</a>  

<a name="drawedit"/>
### Draw and Edit mode
Within the Draw Tab you will find the geometry toolbar on the left side of the screen.  
Every function is symbolized with an icon – If you don’t know the function behind an icon, hover the icon and wait for a tool tip to appear. Some of the functions can be invoked with keyboard shortcuts. This may speed up the workflow.  
Note that the geometry toolbar does not always look the same. It offers different options according to your current task and will only show the available options. There are 4 different modes:  
* **Neutral Mode** <br>
No feature is selected. The toolbar contains three icons (Linestring, Polygon, Extruded Polygon). To access neutral mode press the “Esc” Key to deselect all features or just click outside of feature in the viewer 3d panorama.
* **Drawing mode** <br>
After clicking one of the drawing options, you are in drawing mode. The toolbar’s background has changed to black (this indicates the toolbar’s active state) and you have two options: aborting the drawing activity or saving the currently drawn feature. <br>
How to draw depends on the Drawing Mode you chose:
    * **Linestring:** Click on the 3D panorama to add new vertices to the current linestring. Press the space key to stop drawing.  
    * **Polygon:** Click on the 3D panorama to add new vertices to the current polygon. Polygons have to be closed at the end of the drawing. You can do this yourself by simply clicking on the first vertex of the shape or by pressing the space key. If you leave the shape open and save it, it will be closed automatically.  
    * **Extruded polygon:** You draw a polygon (see above) as a base area. This works best if you mark areas on walls behind 3D objects or floors below 3D objects. After saving the feature, an algorithm will automatically create a prism, which includes the 3D object.  
* **Editing Option Mode** <br>
If you have one feature selected, which was created by you (see <a href="#login">Login</a>) or an anonymous person, the toolbar will contain 2 icons: one for entering the edit mode and one for deleting the feature. If this feature belongs to another person you cannot enter the Edit Mode.  
* **Edit Mode** <br>
The toolbar now shows 6 different icons, while the currently active tool is colored in red. Note that the feature’s outline and vertices also has turned red, indicating you are currently in the Edit Mode. You have the option, to
    * **Abort** the edit mode and delete any changes you have done to the feature. 
    * To **save** the feature with its edit.
    * To **add vertices** to the currently selected shape in order to make it more detailed. Simply click on the outline between two vertices to add a new vertex.
    * To **delete** vertices from the currently selected shape to simplify the feature. Simply click on a vertex to delete it.
    * To *move* vertices for changing the shape of the drawing. Drag and drop vertices.
    * To make a feature *visible/ invisible* from the current viewpoint. This is only necessary if the visibility analysis did not work correctly.  


<a name="filter"/>
### Filter
Filters help users to reduce the displayed content in the spatial viewer. It is possible to combine multiple filters to make more complex queries. Clicking on "Add Filter" in the Spatial Viewer a menu appears and one of the following filter types can be chosen:  
<table><thead>
 <tr><th>Filter Name</th><th>Filter Type</th><th>Values</th><th>Description</th></tr>
</thead><tbody>
 <tr><td>id</td><td>Identificator</td><td>all feature IDs</td><td>filters only the feature with the selected ID </td></tr>
 <tr><td>vp</td><td>Viewpoint</td><td>all viewpoint IDs</td><td>filters features that are visible from the selected viewpoint</td></tr>
 <tr><td>creator</td><td>Creator</td><td>email addresses</td><td> filters features that were created by the selected user</td></tr>
 <tr><td>type</td><td>Geometry Types</td><td>point, line, polygon, multi polygon</td><td>filters features, which are visualized in the selected geometry type</td></tr>
 <tr><td>subject</td><td>Triple Subject</td><td>Geometry features and resources from the triplestore used as subject</td><td>filters all triples, which contain the selected value as subject</td></tr>
<tr><td>predicate</td><td>Triple Predicate</td><td>all resources used as predicate in the triplestore</td><td> filters all triples, which contain the selected value as predicate</td></tr>
 <tr><td>object</td><td>Triple Objects</td><td>Geometry features and resources from the triplestore used as objects</td><td>filters all triples, which contain the selected value as object</td></tr>
 <tr><td>sparql</td><td>SPARQL Query</td><td>insert a SPARQL query</td><td>filters the features in the column ?feature of the result</td></tr>
 <tr><td>selection</td><td>Selection</td><td>-</td><td>filters all selected features</td></tr>
 </tbody>
</table>
After choosing one of these filter types will open another list with all the values you can choose from. If you want to filter for your own features you have to select the Creator filter type and then select your email address. Now only the features you created appear in the Draw and Query Tab. Please note that if you want a feature to be yours   you have to be logged in when you create it.  
You can create **`OR`** filters by selecting the same filter type twice: After you created the filter for your own features you can create another filter with feature type Creator and choose another email address (e.g. your colleagues one). Now every feature will be displayed, that belong to you OR your colleague.  
If you choose another filter type for the second filter you will create an **`AND`** filter: After you created the filter for your own features you can create a new filter with the filter type Viewpoint and choose a viewpoint from the list. Now only the features will be displayed, that belong to you AND are visible from the selected viewpoint.  

**NOTE:** Filters of the same type are connected with **`OR`**. Filters of different types are connected with **`AND`**.  

#### Filtering Feature Properties
The filters Identificator, Viewpoint, Creator and Geometry Type filter the features for their properties. The properties are directly connected to the geometric feature and its ID. This information is stored in the Spatialstore, a PostGIS database. The values for the filters (second list) are queried from this database.

#### Filtering Annotations
The filters for Subject, Predicate and Object query the triples in the repository. The triples are stored in a Triplestore. As values for the filter (second list) you can choose every resource that was used as subject, predicate or object in the repository (depending on what filter type you chose before). If a resource as a preferred label it will be display in the list instead of the whole resource URI (see Chapter <a href="#prefLabel">Preferred Labels</a>).  
If a feature was used as subject or object in a triple, the triple will be displayed next to feature id in the column "id" of the table in the Query Tab , but only if you chose the columns "subLabel" or "objLabel" (see Chapter <a href="#triplecolumns">Triple Columns</a>).

#### Filtering with SPARQL
Using a SPARQL filter you can create own filters that are more complex than the filters for subject, predicate or object. The filter will also query the Triplestore repository and display only the features in the column "?feature" of the result set. It's not shown in the Spatial Viewer, but there are some prefixes you can use in your SPARQL query:
<table><thead>
 <tr><th>PREFIX:</th><th>Namespace</th></tr>
</thead><tbody>
 <tr><td><code>PREFIX rdfs:</code></td><td><code>&lt;http://www.w3.org/2000/01/rdf-schema#&gt;</code></td></tr>
 <tr><td><code>PREFIX rdf:</code></td><td><code>&lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#&gt;</code></td></tr>
 <tr><td><code>PREFIX skos:</code></td><td><code>&lt;http://www.w3.org/2004/02/skos/core#&gt;</code></td></tr>
 <tr><td><code>PREFIX sh:</code></td><td><code>&lt;http://ibr.spatialhumanities.de/vocab#&gt;</code></td></tr>
 <tr><td><code>PREFIX ls:</code></td><td><code>&lt;http://labeling.i3mainz.hs-mainz.de/vocab#&gt;</code></td></tr>
 <tr><td><code>PREFIX rest:</code></td><td>e.g. <code>&lt;http://ibr.spatialhumanities.de/spatialstore_oberwesel/rest/&gt;</code>, <br>depends on the Spatialcontext</td></tr>
</tbody>
</table>

Before applying a SPARQL filter in the Spatial Viewer you might want to test it on the OpenRDF Workbench. The link is provided in the Spatial Viewer Menu Tab.  

**NOTE:** The SPARQL filter was hardly tested and remains very buggy. 

<a name="annotate"/>
### Annotate
With annotations semantic information can be stored in the form of triples. Triples are simple sentences composed of subject, predicate and object to describe facts and circumstances.  
`ChurchOberwesel` `a` `Church .`  
`RightSideAisle` `a` `Zone .`  
`RightSideAisle` `partOf` `ChurchOberwesel .`  
`Feature 123` `locatedIn` `RightSideAisle .`  
`Feature 123` `a` `Painting .`  
The basis of annotations is a vocabulary that needs to be integrated into the Triplestore repository. (For more information about Triplestores and how to integrate and extend vocabularies, see [[Triplestore]]).  For Spatial Viewer demo versions simple vocabularies are provided ready to use. Every vocabulary for the Spatial Viewer holds predicates and classes. With components provided by the vocabulary, it is possible to create instances of a class, classify existing instances (like features) and to express relations between them.  
**NOTE:** Triples can only be deleted in the Triplestore Workbench, so try to avoid incorrect and absurd triples. If you want to know how triples can be deleted, visit [[Triplestore]].  

#### Creating an Annotation
New triples can be created in the Annotate section that is available in the Draw Tab and the Query Tab.  
Clicking on the button for Subject, Predicate or Object will open a list with available values for the selected component. A click on the value will close the list and set the value as a sentence component. For **Subject** you can choose the value from different tabs above the list. The Feature tab will only be available if one or more features are selected. Every selected feature is then listed. The Instance tab lists every Instance from the Triplestore. To be an Instance there needs to be a triple, that classifies a resource using `a` as predicate and a class as object:  
`ChurchOberwesel` **`a` `Church .`**  
`RightSideAisle` **`a` `Zone .`**  
`Feature 123` **`a` `Painting .`**  
In the Text tab it is possible to create new instances. To learn how to create new Instances, see Chapter <a href"#createInstance">Create an Instance</a>.  
The **Predicate** list provides only predicates specified in the vocabulary. As a standard every vocabulary should contain `a` for classification, `note` to add notes for subjects and `prefLabel` (see <a href="#prefLabel">Preferred Labels</a>).  
In the **Object** list can be chosen from four different tabs. The Feature and the Instance tabs are identic to the tabs for the Subject. The Class tab provides every class that was specified in the vocabulary as a class. In the Text tab you can now add every text you want as Object value. To set the text as value, click "Assign" after finishing the text.  


<a name="prefLabel"/>
#### Preferred Labels
The Spatial Viewer displays easy to read names for every resource (features, instances, classes, predicates, ...). This is only possible with "Preferred Labels" specified in the Simple Knowledge Organization System (SKOS - http://www.w3.org/2004/02/skos/). The labels for the displayed names are specified in triples using the "prefLabel" as predicate and a resource URI as subject.  
`http://ibr.spatialhumanities.de/vocab#ChurchOberwesel` **`prefLabel`** `"ChurchOberwesel".`  
`http://ibr.spatialhumanities.de/vocab#Zone` **`prefLabel`** `"Zone" .`  
`http://ibr.spatialhumanities.de/vocab#RightSideAisle` **`prefLabel`** `"RightSideAisle" .`  
The resource URI will be displayed in the Spatial Viewer only if there is no preferred label defined. It is recommended to add labels for resources because of better readability and an easier workflow.  

To add the label for a resource the triple has to be created in the Annotate section. As Subject choose the resource you want to add a label. The Predicate has to be "prefLabel". As Object value insert a text in the Text tab.  

It is not necessary to specify a preferred label for features. The Spatial Viewer will automatically use the feature id as a label. But it is possible to define a preferred label for features. In this case the preferred label will be displayed instead of the feature ID.  
**Bug:** The Instance lists of Subject and Object in the Annotate section provide the full feature URIs instead of their IDs.  

<a name="createInstance"/>
#### Create an Instance  
It is possible to create new Instances in the Spatial Viewer. To do so the Annotate section is used. For Subject value insert text in the Text tab. The text will automatically be set as a the preferred label of the new resource (see <a href"#prefLabel">Preferred Labels</a>). An Instance is characterized by being classified, it needs to be of a class. Therefore, choose `a` as Predicate and some class from the Class tab as the Object value. Only with `a` as predicate and a class as object a new Instance will be created. After saving the new triple the Instance should appear in the Instance tabs of Subject and Object.  
[[images/instance_sideaisleleft.PNG|height=140px]][[images/instance_thescream.PNG|height=140px]]  

#### Multiple Annotations
It is possible to create multiple annotations at the same time. This is only possible for features and can be very useful if the same triple shall be created for different features.  
Example: Multiple features shall be classified as paintings. For every feature a triple like `123` `a` `Painting` has to be created. The triples only differ in the subject value (feature 123, feature 124, ...). Instead of creating only one triple at a time, all features can be classified as paintings simultaneously.  
To do so select multiple features that should be annotated. All selected features are now listed in the Subject field for the annotation. Then, select a predicate value and an object value (`a` as predicate and `Painting` as object as in the example above). Clicking the Save button will create one triple per selected feature.  
[[images/multiannotation.PNG|height=120px]] >>> [[images/multiannotation_result.PNG|height=120px]]  


<a name="table"/>
### Table 
The Query Tab provides the opportunity to put together relevant information in a table. Next to id column, that cannot be hidden, several columns can be added by clicking the "+" button on the right. From the list with all available columns the next column can be selected. For more information about the columns see subchapter <a href="#columntypes">Column Types</a>. Each column has some additional functionality that can be accessed by hovering the header line. It is now possible to sort the table by this column, to delete the column or to resize the column. The id column cannot be deleted or resized but can be sorted by value and sort the selected features to the top of the table. 
  
[[images/table_newcolumn.PNG|height=350px]][[images/table_columns.PNG|height=350px]]  
[[images/columnfunctions.PNG|width=600px]]  
[[images/columnfunctions_id.PNG|width=600px]]
  
Whenever you hover a table cell, all cells with the same value is highlighted in red. Also the feature will be highlighted in yellow in the table and the position of the feature is highlighted in yellow in the Map section on the right. Every feature that is selected by clicking on the id in the table or in Draw Tab will be highlighted in green. Its position is also highlighted in the Map section on the right.  
[[images/highlightedfeature.png|width=600px]]    

There might be multiple table rows with the same feature id in the first column. In this case the lines will differ in information of other columns. Example: Feature 165 is visible from three viewpoints. The table contains three lines for feature id 165 with different values for the viewpoint.  
[[images/multivps.PNG|width=400px]]  


<a name="columntypes"/>
#### Column Types
Since there are two databases in the background (PostGIS and Triplestore databases), so the columns can be divided into two types:
* <a href="#geompropcolumns">Geometry Property Columns</a>
* <a href="#triplecolumns">Triple Columns</a>

<a name="geompropcolumns"/>
##### Geometry Property Columns
The first five columns in the list are Geometry Property Columns. These hold information that is connected to the geometry features (this data is stored in the PostGIS database). The columns are:
<table>
 <tr><td>vp</td><td>Viewpoint</td><td>shows the viewpoints that a feature is visible from</td></tr>
 <tr><td>creator</td><td>Creator</td><td>shows the creator of a feature</td></tr>
 <tr><td>lastedit</td><td>Last Edit</td><td>shows when the feature was edited the last time</td></tr>
 <tr><td>type</td><td>Geometry Type</td><td>shows if the feature is a point, line, polygon or multipolygon</td></tr>
 <tr><td>img</td><td>Image</td><td>shows a screenshot of the feature in the table</td></tr>
</table>  


<a name="triplecolumns"/>
##### Triple Columns
The semantic information is stored as triples in a Triplestore whenever a new annotation was saved. Only if a feature was used as subject or object the triple can be connected to the feature and will be displayed in the same line as the feature id. Note that the same triple can be displayed twice in the table: If one feature was used as subject and a second feature as object, the triple will be displayed in each line next to the ids of both features.  
With Triple Columns there can also be some lines in the table with an empty id cell. This means that there is a triple in the triplestore that is not connected to any feature, i.e. it does not contain the URI of a geometry feature.  

The columns ending with "Label" will show the preferred label for subject, predicate or object. If there is no preferred label for a resource the whole URI will be displayed. You can add a preferred label for this resource by creating a triple with the resource as subject, "prefLabel" as predicate and some text that should be the label as the object (see Chapter <a href="#annotate">Annotate</a> for more information).  
The columns ending with "Type" will show what class a resource is of. This is only possible if the resource was classified in a triple using "a" as predicate and some class as object. For example, for "Church Oberwesel" there is a triple `Church Oberwesel` `a` `Church`. Therefore, the type of "Church Oberwesel" is "Church". For feature with id 1847 there is a triple `1847` `a` `Painting` and another triple `1847` `a` `Feature`. Therefore, feature 1847 is of type "Painting" and is also a "Feature". Chapter <a href="#annotate">Annotate</a> describes how to classify a resource.
[[images/triple_types.PNG|width=600px]]  
Sometimes it is helpful to add additional information for a feature (e.g. the description of a painting). This information is stored as a note (using predicate "note") and can be brought out with the columns ending with "Note" for subjects and objects.  

Here is an overview of the Triple Columns available in the Spatial Viewer:
<table>
 <tr><td>subLabel</td><td>Subject Label</td><td>shows the preferred label of the subject or the URI</td></tr>
 <tr><td>predLabel</td><td>Predicate Label</td><td>shows the preferred label of the predicate or the URI</td></tr>
 <tr><td>objLabel</td><td>Object Label</td><td>shows the preferred label of the object or the URI</td></tr>
 <tr><td>subType</td><td>Subject Type</td><td>show of what class the subject is</td></tr>
 <tr><td>objType</td><td>Object Type</td><td>show of what class the object is</td></tr>
 <tr><td>subNote</td><td>Subject Note</td><td>shows if there is a note for the subject resource</td></tr>
 <tr><td>objNote</td><td>Object Note</td><td>shows if there is a note for the object resource</td></tr>
</table>  


<a name="settings"/>
### Settings
The Settings section of the Menu tab provides different display modes for the features:
* **Fixed Size on Screen** <br> 
Lines and vertices of features have the same width and size, no matter how far they are from the current viewpoint.
* **Change Size when Zooming** <br>
Usually lines and vertices of features become thicker and bigger the closer you look (zoom in). Using this option lines and vertices will become thinner and smaller. No matter how close you zoom in or out, lines and vertices will look the same, because they change their size.
* **Draw Polygon Points** <br>
With this option on also the polygon vertices will be displayed. This allows snapping vertices of new features to vertices of existing features.  

[[images/settings.PNG]]


<a name="export"/>
### Export
The Export section on the Menu Tab provides options for the feature and pointcloud export and the option to download a Report File for the current session.  
[[images/export.PNG]]


#### Exporting Features and Pointclouds
The export itself is available for selected features in the Console section that is displayed in the Draw Tab and Query Tab. The export of point clouds is only available for one feature at a time (only if exactly one feature is selected). The export of geometry features is also available with multiple features selected.  
To change the out you can adjust the following options on the Menu Tab to your needs:  
* **Pointcloud File Format** <br>
Choose if you want your pointcloud in XYZ or PTS format.
* **Features File Format**<br>
Choose if you want the exported geometry features in Well Known Text (WKT), Geography Markup Language (GML) or in X3D file.
* **Coordinate System**<br>
For some Spatialcontexts it is possible to apply a transformation before geometry features or pointclouds are exported. The default option is "Spatialcontext", the coordinate system that the data originally uses. It can be a local coordinate system, e.g. the coordinate system of the "Original Scan Data". If transformations are stored in the database it is also possible to export with "Gauß-Krüger Zone 3" and "WGS-84". If this is not available the export will use "Spatialcontext".

#### Exporting a Report File
Since it is not possible to store any settings in the Spatial Viewer, it is possible to download a Report File for the current session. The Report contains:
* date and time of report creation
* user - logged in or anonymous
* URL of the Spatial Viewer instance
* Spatialcontext
* URI of the Spatialcontext
* applied filters
* selected columns (Query Tab)
* a table which represents the table in the Query Tab with the id column, the selected columns and two additional columns with links to show the features the SpatialViewer and the feature URIs

<a href="images/report_file.PNG" target="_blank">[[images/report_file.PNG]]</a>

<a name="import"/>
### Import
It is possible to add features to the Spatialcontext in the Import section of the Menu tab. Only the import of features in WKT and EWKT format will be accepted.  
[[images/import.PNG]]

<a name="login"/>
### Login
The Login is available in the top of the Menu tab. You can also use the Spatial Viewer as an anonymous user.  
[[images/login.PNG|height=40px]]  [[images/logout.PNG|height=40px]]

#### Why Login?
If you want to protect the features you created, you can login in with OpenID. Every feature you create will be connected with your email address. These features can only be edited and deleted when logged in with this account. Every feature that is created by an anonymous user can be edited or deleted by every other user and will not be safe.

####What Information is used?
Spatial Viewer will use your OpenID account for identification. You can login with OpenID using your Google Account. For further information visit http://openid.net/get/. Spatial Viewer will only safe your email address if you create or edit a feature.  
**NOTE:** The email address you use will then be visible to every other user of the Spatial Viewer!