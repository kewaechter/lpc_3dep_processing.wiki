# Find and Download LiDAR Data  

- Go to the [The National Map](https://viewer.nationalmap.gov/basic/) to begin the search.  
- Identify what area(s) you want data to cover. Zoom into your area of interest (AOI) in the map viewer.  
- Under _Data_, expand _Elevation Source Data (3DEP) - Lidar, IfSAR_ and check the radiobox for _Lidar Point Cloud (LPC)_. Also click on _Show Availability_ under _Lidar Point Cloud (LPC)_ to display data availability on the map viewer.  
- In the top of the map viewer, click the radiobox for _Box/Point_.  
- Draw a bounding box around the maximum extent of your AOI.  
- Click _Find Products_.   
- Explore the different LPC tiles in your AOI. Toggle footprints on and off. 
- Download tiles:  
    - Manual method:
        - 2 options: 
            - Click _**Download LAS**_ or _Download LAZ_ on each tile you want to download.
                - LAS files are the uncompressed LPC files. They consist of rows of **x**, **y**, **z**, **intensity**, **classification**. LAZ files are the compressed LPC files. Unless you're avoiding performance problems, download the LAS to save yourself a step.  
            - Follow the steps to download and use [uGet](https://viewer.nationalmap.gov/uget-instructions/index.html) (not recommended).  
    - Batch method:
        - In the _Available Products_ page, click _Save as CSV_.  
        - Open the csv, select and copy all in column _downloadURL_.  
        - In text editor, paste file URLs. For each line, format a command string to download files. Recommend **curl** for Linux/Mac, [**wget** for Windows](https://www.gnu.org/software/wget/).  
- In the _Available Products_ page, click _Info/Metadata_ for each file you've downloaded. This will open that file's metadata in a new tab. Explore this page. View the metadata.  
    - When (year, month, season) was the LiDAR data collected?  
    - Find out spatial reference information. Note the projection, datum, units.  
- Move the files into a working directory that you own.  

# (optional) Extract LAZ Files Into LAS Files  
- Visit [https://rapidlasso.com/lastools/download/](https://rapidlasso.com/lastools/download/) to download LAStools.  
    - LAStools is a licensed software suite for processing and analyzing LiDAR data. Some utilities, such as the one we're using (_laszip_), are free to use.  
- LAStools runs on Windows.  
    - For Mac/Linux users, you have a few options. You can create a Docker container (better for production) or you can use a Windows emulator (easiest for manual runs).  
        - I use [Wine](https://www.winehq.org/).  
- From the terminal/Wine terminal, create a simple loop to run through LAZ files. This will extract the LAS files from the LAZ files within the same directory.   
```
lastoolspath=.../LAStools/bin
cd $lastoolspath

lasfilespath=.../*
for file in $lasfilespath
    do wine laszip -i $file
    echo "Processed $file"
    done
``` 

# Download WhiteboxTools  
- To create raster files from LPC data, let's use WhiteboxTools, a free and open source Python package released by Dr. John Lindsay (University of Guelph).  
- Visit [https://jblindsay.github.io/ghrg/WhiteboxTools/download.html](https://jblindsay.github.io/ghrg/WhiteboxTools/download.html) to download for your operating system.  
- Unzip the folder and save it in a directory that you can find again.  

# Install Python  
- Visit [python.org](https://www.python.org/downloads/) and download Python for your operating system.  
    - Recommend installing the second-newest release. There's generally more compatibility to newest-1 or -2 versions for most packages.  
- Install Python.  

# Create Raster Files from LPCs   
- Start a Python session:  
    - Open a terminal window: 
        - Windows: _Start_, _All Programs_, _Accessories_, _Command Prompt_   
    - In terminal, type `python3`.  
- In your Python session, import necessary packages.  
```
import os, sys, time
sys.path.append('<directory where the Whitebox Tools folder is located, not the WBT folder itself>')
import WBT
from WBT.whitebox_tools import WhiteboxTools
wbt = WhiteboxTools()
``` 
- Set path variables.  
```
inputpath = <directory where your LAS files are stored> # end string with a '/'
outputpath = <directory where you want your raster files to be created> # end string with a '/'
```
- Create a simple loop to iterate through creating raster files.  
    - This example uses Inverse Distance Weighting as the interpolation method. Read about [the function in the WBT manual](https://jblindsay.github.io/wbt_book/available_tools/lidar_tools.html#LidarIdwInterpolation).  
        - What are the different arguments? How do you determine what to input?  
```
for file in os.listdir(inputpath):  
    start = time.time()
    # make sure you're only operating with LAS files  
    if file.endswith('.las'):
        # create a substring from the file name to use in creating the output file name  
        mainname = file.split('.')[0] 
        # create a string with the full input file path  
        inputfilepath = f'{inputpath}{file}  
        # create a string with the full output file path  
        outputfilepath = f'{outputpath}{mainname}.tif'  
        # use WBT IDW function to create/save a DEM from the LAS file. 
        wbt.lidar_idw_interpolation(
            i=filepath,  
            output=outputfilepath,  
            parameter="elevation",  
            returns="last",  
            resolution=1.0,  
            weight=1.0,  
            radius=2.7)  
        # use WBT to create point density raster  
        wbt.lidar_point_density(  
            i=inputfilepath,  
            output=f'{outputpath}{mainname}_pd.tif',  
            returns="all",  
            resolution=1.0,  
            radius=1.0) # only interested in within cell points  
        # use WBT to correct gaps within the interpolated DEM  
        wbt.fill_missing_data(
            i=outputfilepath,  
            output=f'{outputpath}{mainname}_gapless.tif',  
            filter=11)  
    end = time.time()
    print(mainname, "PROCESSED:", end-start, "seconds")  
```  
# Check Your Work!  
- If the previous steps were successful, you've created DEMs using LiDAR point clouds!  
- Open up the interpolated, gapless, and point density files in your favorite GIS viewer program.  
    - Don't have a GIS viewer installed? Try [the most recent stable version of QGIS](https://www.qgis.org/en/site/forusers/download).  
    - Are there any problems?  
        - Don't forget to define your spatial reference. Look up the EPSG or ESRI code for the spatial reference that was used for your data at [epsg.io](https://epsg.io/).  
