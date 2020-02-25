_**Li**ght **D**etection **a**nd **R**anging_ is an _active remote sensing system_ that measures travel time and reflection between objects, surfaces and a sensor using laser scanning. With LiDAR, pulses of light are emitted from a rapidly firing laser. The light reflects off of things between the sensor and the ground, reflecting energy back to the sensor where it's recorded. The amount of energy reflected (_intensity_) and its travel time are used to calculate distance traveled and converted to elevation. It requires a laser, GPS and inertial measurement unit to estimate the height of objects on the ground.  

### How LiDAR Works:
[![alt text](https://dmpublisher.s3-us-west-2.amazonaws.com/old-dm/directionsmedia.net/media/directionsmag/channels/pressreleases/Picture11.png)](https://youtu.be/EYbhNSUnIdU "How LiDAR Works")      

### LiDAR Returns:   
- The sensor receives a waveform or distribution of energy. It can be recorded in 2 different ways:  
    1. A **Discrete Return** LiDAR System records individual (discrete) points for the peaks in the waveform curve. Discrete return LiDAR systems identify peaks and record a point at each peak location in the waveform curve. These discrete or individual points are called returns. A discrete system may record 1-4 (and sometimes more) returns from each laser pulse.   
    2. A **Full Waveform** LiDAR System records a distribution of returned light energy. Full waveform LiDAR data are thus more complex to process however they can often capture more information compared to discrete return LiDAR systems.   

### How accurate is LiDAR?  
- It varies by each collection. As a user, you should **always** read the accompanying survey report, any existing QAQC documentation, and check the dataset yourself for _points per meter_ and _root mean square error from a known source_ (harder).  
    - A benefit of using data products from documented sources, like the USGS 3DEP Program, is that work has already been done to classify and verify ground points.  
        - [Check the base specifications!](https://www.usgs.gov/core-science-systems/ngp/ss/lidar-base-specification-online)   
- High density LiDAR can have upwards of 8 points per meter, which yields a horizontal resolution of 30 cm or less and vertical resolution of 20 cm or less. The complex the surfaces that reflect the LiDAR pulses, the more the energy scatters and is lost.  
- When processing LiDAR products, ensure that you have 3 discrete points per cell/unit.  

### LiDAR isn't just airborne! Terrestrial LiDAR is an efficient method to scan and map [extant buildings](https://www.nationalgeographic.com/news/2015/06/150622-andrew-tallon-notre-dame-cathedral-laser-scan-art-history-medieval-gothic/), excavation units, and other objects.  
- So why use LiDAR instead of cheaper technologies, like photogrammetry with optical imagery?  
    - Because LiDAR pulses can effectively penetrate through vegetation canopies and return data from the ground surface where photogrammetry only sees the canopy surface. LiDAR is best at placing and measuring **volumes** of objects/surfaces and their spatial relationships.   

_Sources_:

[The Basics of LiDAR - Light Detection and Ranging - Remote Sensing](https://www.neonscience.org/lidar-basics), National Ecological Observatory Network (use case: tree canopy)  
[Technical Specification Ranges from US Fish and Wildlife Service](https://nctc.fws.gov/courses/references/tutorials/geospatial/CSP7304/documents/Lidar.pdf)  
[Lidar 101: An Introduction to Lidar Technology, Data, and Application](https://coast.noaa.gov/data/digitalcoast/pdf/lidar-101.pdf), National Oceanic and Atmospheric Administration  