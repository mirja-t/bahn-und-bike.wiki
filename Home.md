## To Dos

+ Add interactive functionality like activation of more than one veloroute section
+ Improve performance by rendering trainlines from queues rather than arrays
+ Optimize for mobile devices
+ Add data for other cities
+ Add train connections that include a change

## Change Log

#### 2022-02-10

![dynamically rendered polylines](https://raw.githubusercontent.com/mirja-t/bahn-und-bike/master/assets/images/combined-routes.png "Trainlines rendered dynamically")

+ Add combined veloroute feature 
When a leg of a chosen cycling path is clicked, possible cycling route combinations are shown, if any exist. If clicked, alternative train stations as start and end point of the trip are listed.

#### 2022-03-15

+ Added extra hover states for cycling routes on map in order to highlight interactive elements
+ Added list of cycling route legs for an alternative way to activate cycling route legs and show related info
+ Deactivate unrelated train line info when a cycling route leg without connection to previously picked train line
+ Removed separation of functions when last train station or train line is clicked in order to improved user experience

#### 2022-03-16
+ Added new feature to make the map draggable and scrollable by user input

#### 2022-03-27
+ Improved cycling route selection: Start destination excluded
+ Improved cycling route section grouping: Grouped by available train changes

#### 2022-04-25
+ Improved GUI design
+ New feature trainroutes with connecting trains
+ New checkbox for direct or indirect connections
+ New trainline data structure: tree data