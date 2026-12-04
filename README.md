# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE: 19.11.26

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
 Open Autodesk Fusion and create a new design. Set the document units 
to millimetres (mm). 
2. Start a sketch on the XY plane and draw the base mounting plate with the 
required dimensions. 
3. Mark and create the pivot pin holes at the specified positions. 
4. Apply the necessary dimensions and constraints to complete the sketch.
<img width="647" height="702" alt="image" src="https://github.com/user-attachments/assets/f05aaee9-983f-4a06-ba6f-656c15afd194" />
5.Extrude the base plate profile to the required thickness and save it as a 
separate component 
6. Use the built-in Spur Gear generator (under Utilities > Add-Ins) to 
create two identical spur gears with matching module and tooth counts. 
## OUTPUT:<img width="731" height="297" alt="image" src="https://github.com/user-attachments/assets/5ea49b6b-b4bc-4a07-bb9f-f7a5717e11f1" />
7 Sketch and extrude the inner white parallel connecting links with 
accurate center-to-center hole distances. 
8 Sketch and extrude the outer gripper arms and angled jaws to match the 
linkage geometry. 
9. Apply small Fillets and Chamfers to all sharp outer edges and pin holes 
for smooth mechanical clearance. 
<img width="807" height="327" alt="image" src="https://github.com/user-attachments/assets/cabf0482-e38d-42a2-85fa-dcb34390ea25" />
10 Insert all individual components (base plate, two gears, two inner links, 
and two gripper jaws) into a main assembly file. 
11. Apply a Rigid joint or Ground the base plate so it stays fixed in the 
workspace.  
12  Use Revolute joints to attach the two spur gears to their respective 
pivot pins on the base plate. 
<img width="708" height="547" alt="image" src="https://github.com/user-attachments/assets/53892cb6-0d04-4fd3-b3fa-7280af7c21b0" />
13. Adjust the rotation angle of one gear slightly so its teeth mesh cleanly 
into the valleys of the second gear without interference. 
14. Create a Motion Link between the two gear revolute joints with a -1 
ratio so they rotate in opposite directions at equal speeds 
15. Connect the inner white links and outer gripper jaws to the base and 
gears using Revolute joints to complete the four-bar parallel linkage. 
<img width="676" height="776" alt="image" src="https://github.com/user-attachments/assets/86054940-e7a7-494e-9cea-2ea446b360f7" />
16. Enable Contact Sets and check the gear movement by dragging one gear 
to ensure the jaws open and close smoothly without interference. 
17. Save the final assembly and create a 2D engineering drawing with 
assembled and exploded views for documentation.

##ouput
<img width="757" height="465" alt="image" src="https://github.com/user-attachments/assets/8a006ffa-930c-449a-b158-981723e7a791" />
<img width="762" height="507" alt="image" src="https://github.com/user-attachments/assets/4bb0f838-e77f-4089-85e1-94c5e67c2047" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up 
approach in orthographic view has been done 
