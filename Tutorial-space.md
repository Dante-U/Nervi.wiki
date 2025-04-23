


# Space

Nervi introduce the concept of [space](./space.scad). Space allow you to define a volume who can correspond to a room a logical space or anything you want to define as a space.

> [!IMPORTANT]  
> By default a space is not visible. To view a space you need to set debug to **True**


```openscad
include <Nervi/space.scad>
space(l=3,w=2,h=2.3,debug=true);
```
![Figure 1](images/tutorials/space_1.png)

Space can be defined using scoped variables : 

```openscad
include <Nervi/space.scad>
$space_length = 4;
$space_width  = 3;
$space_height = 2;
$space_wall   = 300;
space( debug=true );
```
![Figure 2](images/tutorials/space_2.png)

Space can exclude walls using exclude arguments. To exlude wall provide direction to except like **FRONT** and **RIGHT** in the following example :   

```openscad
include <Nervi/space.scad>
space(l=3,w=2,h=2.3,debug=true,except=[FRONT,RIGHT]);
```
![Figure 3](images/tutorials/space_3.png)

## Metrics

Nervi provide metrics for several main modules. When provided the module has a info flag argument to trigger display of metrics like : 

```
include <Nervi/space.scad>
space (2,2,2,debug=true,info=true);
********************
        Info        
********************
              Volume: 8 m³ 
                Area: 4 m² 
           IFC Class: IfcSpace 
            IFC Type: SPACE 
            IFC GUID: 09CB35AE-1D46-5BAB-85C8-88BC31408230 
********************
```
 
## Walls 

Nervi provide a way to attach any kind of objects to walls. 

You can attach any children to wall using [`attachWalls()`](./space.scad#module-attachwalls).

```openscad
include <Nervi/space.scad>
space(3,3,3,debug=true)
	attachWalls( faces = FRONT)
		text($anchor,halign="center",size=200,$color="Red");
```
![Figure 4](images/tutorials/space_4.png)

If you don't provide faces it will take all wall excluding the sides defined in space **except** argument. You can force to attach to all walls by switching argument **force** to true.

```openscad
include <Nervi/space.scad>
space(3,3,3,debug=true,except=[FRONT])
	attachWalls()
		color("IndianRed")
		linear_extrude(100)
		text("OK",halign="center",valign="center",size=1200,$color="Red");
```
![Figure 5](images/tutorials/space_5.png)




[`attachWalls()`](./space.scad#module-attachwalls) provides wall length,height,thickness,orientation and an inside flag scope variables : 

|Variable|Definition|
|---|---|
|$wall_length| Length of the corresponding wall taking into account wall except|
|$wall_height| Height of the corresponding wall in meters|
|$wall_inside| Flag defining true for inside wall and false for outside|
|$wall_orient| Normal vector of the face|

```openscad
include <Nervi/space.scad>
$space_length = 4;
$space_width = 3;
$space_height = 2;
$space_wall = 500;
space(debug=true,except=[FRONT,RIGHT])
	attachWalls( placement="inside" )
		color("indianRed")
		linear_extrude(200)	polygon(anchorInfo("geom"));
```
![Figure 7](images/tutorials/space_7.png)



 








Technicaly localization of walls are defined using anchors. 

|Side|placement|Name|   
|---|---|---|
|Left|Inside|LEFT_INSIDE|
||Outside|LEFT_OUTSIDE|
|Right|Inside|RIGHT_INSIDE|
||Outside|RIGHT_OUTSIDE|
|Front|Inside|FRONT_INSIDE|
||Outside|FRONT_OUTSIDE|
|Back|Inside|BACK_INSIDE|
||Outside|BACK_OUTSIDE|






















