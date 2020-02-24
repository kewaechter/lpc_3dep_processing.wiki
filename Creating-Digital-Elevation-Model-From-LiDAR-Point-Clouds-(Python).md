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
        - 2 options: click _Download LAS_ or _Download LAZ_ on each tile you want to download ; follow the steps to download and use [uGet](https://viewer.nationalmap.gov/uget-instructions/index.html) (not recommended)  
    - Batch method:
        - In the _Available Products_ page, click _Save as CSV_.  
        - Open the csv, select and copy all in column _downloadURL_.  
        - In text editor, paste file URLs. For each line, format a command string to download files. Recommend **curl** for Linux/Mac, [**wget** for Windows](https://www.gnu.org/software/wget/).  
- In the _Available Products_ page, click _Info/Metadata_ for each file you've downloaded. This will open that file's metadata in a new tab. Explore this page. View the metadata.  
    - When (year, month, season) was the LiDAR data collected?  
    - Find out spatial reference information. Note the projection, datum, units.  
- Move the files into a working directory that you own.  


## Windows  


## Mac/Linux  


##
