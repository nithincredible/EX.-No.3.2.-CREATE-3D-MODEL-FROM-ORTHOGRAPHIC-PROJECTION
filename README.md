# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 20.11.26
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1. Open Autodesk Fusion 360 and create a new Part Design.
- Set the document units to millimetres (mm).
- Select Create Sketch and choose the XZ plane (Front View).
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/6bbc5892-260a-4765-a721-d676255f80f7" />

2. Draw the main front profile.
- Select Create > Circle > Center Diameter Circle.
- Draw a circle of diameter 220 mm (R110 mm) at the origin.
- Select Create > Rectangle > Center Rectangle and draw a 120 × 120 mm rectangle centred at the origin.
- Trim all the portions below the X-axis.
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/2448d621-522c-4835-93fa-5093d82911bf" />

3. Extrude the main plate.
- Click Finish Sketch.
- Select Create > Extrude and choose the combined semicircular profile.
- Extrude it symmetrically by 75 mm and click OK.
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/881af946-7d97-44ff-ac01-0ecc1406f8e3" />

4. Create the central hole.
- Select the XY plane and create an offset construction plane at a height of 110 mm from the base datum.
- Create a sketch on this plane and draw a 20 mm DIAMETER circle at the centre of the arched portion.
- Finish Sketch and select Create > Extrude.
- Set the operation to Cut, choose Through All and click OK.

5. Draw two concentric circles on the base plate.
- Select the top face of the base plate and create a sketch using the XY plane.
- Draw two concentric circles of diameters 40 mm and 120 mm on the X-axis.
- Set the distance between their centre and the vertical side of the profile to 150 mm.
<img width="607" height="578" alt="image" src="https://github.com/user-attachments/assets/56cf8bdb-89e3-4e5b-9996-479e41f01488" />

6. Draw the connecting lines.
- Select Create > Line.
- Draw a horizontal line from the circumference of the circle to the profile.
- Repeat the same operation on the opposite side.

7. Trim and complete the sketch profile.
- Select Modify > Trim.
- Trim the outer circle portion that lies on the profile.
- Connect the two horizontal lines using a vertical line.
- Click Finish Sketch.
<img width="607" height="451" alt="image" src="https://github.com/user-attachments/assets/1d4e361b-21e3-4803-a25f-a9161c30428b" />

8. Extrude the side arch.
- Select Create > Extrude and choose the circular profile.
- Extrude it upwards by 30 mm and click OK.
- Select Modify → Press Pull.
- Pull the side of the newly extruded profile towards the main arch by 5 mm.

9. Create the mirror feature.
- Select Create > Mirror.
- Choose the right-side small arch as the object.
- Select the YZ plane (Left Side View) as the mirror plane.
- Click OK to create the final model.
<img width="600" height="542" alt="image" src="https://github.com/user-attachments/assets/f87f0377-b4b3-4caf-8b7f-04181faf3cbc" />

10. Save the completed 3D model.
- Select File > Save.
- Provide a suitable file name.
- Ensure the completed model is saved.

11. Create the engineering drawing.
- Select Design > Drawing > From Design.
- Choose the required drawing standard, sheet size and orientation.
- Place the base view on the drawing sheet.
- Use Projected View to place the front, top and right-side views.

12. Complete and save the drawing.
- Place an isometric view in an open area of the drawing sheet.
- Use the Dimension tool to add 420, 300, 150, 110, 60, 120 and 30 mm.
- Add diameter 40, diameter 20, R60 and R110 dimensions.
- Save the completed engineering drawing.


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198823540-38a1b79a-1f68-4876-add9-adf59b98b386.png)

## OUTPUT:
<img width="820" height="500" alt="Screenshot (69)" src="https://github.com/user-attachments/assets/56c199e3-189a-47b0-b887-13b79a281d93" />
<img width="820" height="500" alt="Screenshot (70)" src="https://github.com/user-attachments/assets/efb95e2b-e85b-48c3-a8e3-c1632b602cc9" />

## RESULT:
Thus, 3D model is created from orthographic projection.



