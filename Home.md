# Printed Circuit Board - Addis Arduino 

Addis Arduino is designed in Addis PCB Design LLC and I led and co-build in the product. Addis Arduino is a clone version of Arduino Uno but at a cheap price, we have able to reduce the cost by 33% in Ethiopia. Some Arduino has 2 layer design which might reduce the quality of the product on a long term plan. Our Addis Arduino has 4 layers and so way robust and quality comparing to 2-layer designers. 
![Addis Arduino](https://github.com/Ambasa/PCB/blob/master/Images/Addis_Arduino_Front.jpg)
## Schematics Design of Addis Arduino 
The logical design of the required circuitry is the first step in the PCB design process. A schematic consists of components and wires connected. The schematics capturing is designing the schematics by connecting the symbols of each component. To design the schematics the following process and steps are followed. Things that consider while doing schematics: 
### Segregating schematic sheets by function 
Segregating the big project to the smallest one is very essential in the design of PCB. The segregation for the schematics was provided by the customers. The generation of the schematics sheets is modified a bit depending on the interest of schematics visualizations.
### Create a system for designations
After schematics capturing the next step is to designate each component so that each of them had different designations. This helps the designer to know the name of each component. 
### Using Net and Port Labels 
The easiest way to represent a physical connection between two pins is to draw a wire connection. When schematics are getting more complex drawing a wire connection between two physical connections might not be possible. In such kind of scenario using net and ports labels is a better option.
### Adding useful comments 
Comments are useful for reminding important information and this might help to minimize issues for a person who checks and study the captured schematic design. Comments also help to give basic information like the version, date, and author of the schematics.
### Footprint - Land Pattern
A footprint is a collection of though-holes and/or surface-mount pads that match the terminal geometry of the physical part. A footprint can also have lines, shapes, and text that are collectively referred to as the silkscreen. A designer must include a footprint for every component used in the design.
### Source of components symbol and footprint 
1. Library of Altium designer and online websites like www.ultralibrarian.com www.snapeda.com www.octopart.com and so on.
2. Customed made Symbol and footprint 
In the process of schematics design the designer might find a component that is not available in the libraries and the internet, sometimes customers use a dedicated and unique component. In such kind of scenarios, the PCB designer needs to create a symbol and footprint manually for those specific components using the help of component DATASHEET. 

![Addis_Arduino_Schematics](https://github.com/Ambasa/PCB/blob/master/Images/Addis_Arduino_Schematics.PNG)

## Rechecking and Preparing BOM 
After schematic capturing the next step is to recheck the design and then after qualification creating a Bill of Material - BOM for the schematics capture. 

## PCB Layout Design - Physical Design 
The layout design is the physical design of the required circuitry. It is one of the most important design elements within the design of electronics products. Layout design includes choosing board size, components placement, components checking, routing, and testing. The component placement and checking are done:
1. Component Placement 
The placement of components is very essential to design a good-quality board. The following guidelines are used while placing components:
* Separate digital and analog signal components.
* Adhere to board edge clearance rules.
* Follow component spacing rules 
* Do not concentrate high-temperature components in the same area of the board. 
* Align similar components and ICs 
* Minimize trace length between components
2. Checking the footprint of each component 
The size of the footprint for the layout design must be the same as the actual size of the component. The actual size of the components can be found on the datasheet that the manufacturer makes it available on the internet. This stage of the design is very critical so the PCB designer is responsible to recheck if the footprints of every component that is used on the design are the appropriate one or not. If the footprint is not correct, the designer needs to find another solution to get the correct one.
3. Routing 
Placement of the component is more like the foundation of a house. Using a gridding system (larger grids whenever possible such as 2.0mm, 1.0mm, .5mm) and to place the components is very critical. Routing is a step in the design of PCB, it builds on a preceding step, called placement, which determine the location of each active elements on an IC or component on a PCB.
![Addis_Arduino_PCB_Layout_desgn](https://github.com/Ambasa/PCB/blob/master/Images/Addis_Arduino_PCB_Layout_desgn.PNG)

4. Generating Gerber file
With components placed, routed, and vias added, we are essentially ready for a Gerber file to be produced. The PCB Gerber file will be used by ab=ny manufacture to produce a prototype out of it.

5. PCB Fabrication and Assembly 
![Addis_Arduino_Front](https://github.com/Ambasa/PCB/blob/master/Images/Addis_Arduino_Front.jpg)

![Addis_Arduino_Back](https://github.com/Ambasa/PCB/blob/master/Images/Addis_Arduino_Back.jpg)