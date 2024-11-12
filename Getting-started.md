This guide will show you how to set up and configure QGIS ETL to run jobs.
At the end, the system will be configured to run a simple job, performing an ETL task - loading, manipulating, and writing data.

## Setup

### Step 1 - unzip 
Head over to the repo, and fetch the latest release. This will download a zip file. 
This will get you a zip file containing the application. Unzip this archive where you want to have it in your system.
- We will place it in c:/Apps for this guide.

When it is unzipped, you will have a folder like this : 

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/unpack.png" width="75%" height="75%"> 

### Step 2 - settings.json
The first step we need to do is to go through the process of creating the settings.json file in the root.
Make a copy of the file settings_template.json, and rename it to settings json. 

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/settings.png">

\
Open the settings.json file in a text editor, at you will see:

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/settings_template.png" width="50%" height="50%">

\
The first 6 elements are required - if they are not set correctly, the application will not run.

Qgs_PrefixPath and QGIS_Plugin_Path can be derived from the same location - the location of your QGIS installation. Depending on how you have installed QGIS, this path may be placed in different locations. When you have found it, navigate to the plugin folder like this:

<img src="https://github.com/MFuglsang/QGIS_ETL/blob/ressources/images/quickstart/qgis settings.png"> 

\
Both can be derived from this location:\
"Qgs_PrefixPath":"C:/App/OSGeo4W/apps/qgis"\
"QGIS_Plugin_Path":"C:/App/OSGeo4W/apps/qgis/python/plugins"

QGIS_ini_Path is a little more tricky. it is found in the root of your default user-profile in QGIS. To fetch it the easiest way, open QGIS, open the Python prompt and type: _print(QSettings().fileName())_

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/qsettings.png"> 


\
"QGIS_ini_Path":"C:/Users/xxxxx/AppData/Roaming/QGIS/QGIS3/profiles/default/QGIS/QGIS3.ini"

\
The last two mandatory parameters are the temp and log directories. These are used for system outputs.
These can be any folder, in this example, we will put both into c:/temp:

"logdir" : "c:/temp/",\
"TempFolder" : "c:/temp/",

Now the settings file is completed with the required data.
<img src="https://github.com/MFuglsang/QGIS_ETL/blob/ressources/images/quickstart/settings_filled.png"> 

\
### Step 3 - The python project file.
Navigate to the python folder, and locate the file boilerplate.py. Make a copy of this file, and rename it to MyProject.py
Open and examine the content of the file - there is not much in it yet:

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/py_boilerplate.png"> 

\
Let's keep the file open, we will use it in a short while, we just have one more file to modify before we can start to code the ETL job.

\
### Step 4 - The project cmd file.

Go to the root folder of the application, and locate the file boilerplate.cmd. Make a copy of this file, and rename it to MyProject.cmd
Open this new .cmd file:

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/myproject_cmd2.png"> 

\
We need to fill in both the missing parameters: The path to python-qgis.bat, and the path to the MyProject.py file we created in the previous step.
Again depending on how you have made your QGIS installation, the path to python-qgis.bat is different. In a OSGEO4W installation, it is in the OSGEO4W\bin folder. In a standalone QGIS installation, it is in QGIS\bin. The path to the MyProject.py depends on where you have placed your project.
Fill out the file:

\
<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/myproject_cmd3.png"> 

\
Now, the project is configured to run the project file MyProject.py - and we will now turn our focus on developing our ETL model


## Development
For this tutorial, we will load data from a WFS service, reproject it, and store it on disk in a Geopackage.
The WFS service that we are going to use, contains bus routes and stops - and we are interested in getting the bus stops out.
The service comes in EPSG:25832.

The service:
```
https://geofyn.admin.gc2.io/wfs/geofyn/fynbus/25832?
```
The Typename we are lokking for, is Fynbus:stops

\
For it to work in our code, we need to turn it into a QGIS URI string. the simplest way to do that is to let QGIS load the layer for you and extract the information.
When the layer is loaded, go to the properties of the layer, and select 'Information'- here the URI string can be copied:

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/Fynbus_qgis.png"> 

\
The string we are going to use as URI is:
```
"srsname='EPSG:25832' typename='fynbus:stops' url='https://geofyn.admin.gc2.io/wfs/geofyn/fynbus/25832'"
``` 
As you can see, it copies right out of QGIS...

\
Now, it is time to go to our project and start to code the operations. We go to our Myproject.py file. We recommend using Visual Studio Code, as it will give you typing hints etc.

\
From the boilerplate, the code is empty:

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/vscode1.png" width="50%" height="50%"> 

\
We can try and run the code as it is, verify that all configurations are correct, and see how that program executes.
Go to the root folder of your project, and run the MyProject.cmd file. This will open a terminal window, which reports the execution progress.
When it finishes, go to the folder that was specified as LogPath in the config, and locate the new log file from this run. It has the project name and timestamp in the filename.

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/dryrun_log.png"> 

\
This is the basic format of the log file generated on each run. It validates the configuration, examines the environment and operating system, and finally, it starts to execute the script - which in this case is empty.
Now we have confirmed that the boilerplates and configuration of our project are valid, and we can build the code to manage the data.

The process has three steps: Load, reproject and write.

\
1. Load data
The code is structured in classes - the three main ones are going to be used her. First we create a reader, by invoking the Input_Reader class:
Then, we construct our input layer, by calling the 'wfs' method on our reader. By calling this method, we are going to give it just one parameter - the URI that we constructed in QGIS. we assign the output layer to a variable, in this case we call it wfslayer, for easy readability of this example. 
```
reader = Input_Reader
wfslayer = reader.wfs("srsname='EPSG:25832' typename='fynbus:stops' url='https://geofyn.admin.gc2.io/wfs/geofyn/fynbus/25832'")
```

\
Next, we must do the reprojection of the data from EPSG:25832 to EPSG:4326. for this, we will create a worker, which will be able to perform operations on layers. This is based on the Worker class. QGIS knows the ESPSG code of the layer, so all we need to specify is the target code (we omit the 'EPSG:', so it is only an input integer here...)
```
worker = Worker
reprojectedlayer = worker.reproject(wfslayer, 4326)
```

\
Finally, we will write our reprojected layer to a Geopackage file. For this, we will use our Output_writer class.
On the writer, we will call the 'geopackage' method, which takes four arguments: Layer to write, layername in the geopackage, the geopackage file to write to, and an option to overwrite the Geopackage.
```
writer = Output_Writer
writer.geopackage(reprojectedlayer,'Busstops','c:/temp/fynbus.gpkg',True)
```

\
Now, the code looks like this:
<img src="https://github.com/MFuglsang/QGIS_ETL/blob/ressources/images/quickstart/vscode2.png"> 

\
Now, let's call our MyProject.cmd file, and wait for it to finish. It won't take long, the QGIS engine is super fast.
When the job finishes, let go and inspect the log file that is created. The start parts are the same as all other runs, but the script part at the bottom is now different:
<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/final_log.png"> 

\
As the log states, it reads a total of 4706 features from the source with the wfs reader. it channels these features through the reprojector worker - also returning the same 4706 features (which indicates no geometry problems). Finally, it writes the features to the Geopackage, and the job ends with success ❤️ 

\
To end this tutorial, let's just examine the output geopackage in QGIS:
<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/quickstart/qgis_final.png"> 

\
As we can see, all is executed nicely. The name and layer of the geopackage are set, the EPSG code is set according to the reprojector, and the 4706 features are all present. 

\
This concludes this quickstart tutorial. The next step is to browse the wiki here, to find out which methods are available in Input_reader, Worker, and Output_Writer classes. 

On behalf of the Q-ETL team, Enjoy 😃 













