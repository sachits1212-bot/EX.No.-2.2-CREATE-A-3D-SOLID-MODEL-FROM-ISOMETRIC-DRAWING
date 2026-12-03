# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING  

## AIM: 

To create a 3D solid model of the given mechanical component/bracket using Autodesk Fusion 360 based on the provided engineering sketch and dimensions.

## REQUIREMENTS:

1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

Step 1: Modeling the Base Plate:

   1.Open Autodesk Fusion 360 and create a new design.  
   
   2.Click on Create Sketch and select the XY Plane (Top Plane).  
   
   3.Use the Slot rod (or draw two circles of radius R18 connected by lines) to create the base plate profile with an overall length/width Of 56 mm.  
   
   4.Inside the circular ends, sketch two concentric circles, each with a diameter of 16 mm.

<img width="723" height="707" alt="Screenshot 2026-10-24 203159" src="https://github.com/user-attachments/assets/3f34bc47-1eb9-4a62-abcc-833f66e5eb60" />

<img width="942" height="658" alt="Screenshot 2026-10-24 203225" src="https://github.com/user-attachments/assets/56fb00ba-7e83-490b-9605-dff800cc1250" />

   5.Click Finish Sketch  
   
   6.Press E (Extrude), select the base profile (excluding the holes), and extrude it upwards by 8 mm to form the base plate 

<img width="477" height="602" alt="Screenshot 2026-10-24 203258" src="https://github.com/user-attachments/assets/e953a5e1-b9f1-4e5c-881d-423809ba0f51" />

<img width="923" height="655" alt="Screenshot 2026-10-24 203321" src="https://github.com/user-attachments/assets/30598d43-9661-435d-ae2d-d5bc2337d6ad" />

Step 2: Modeling the Vertical Column and Applying Chamfer (Two Distances 
Mode)  

   1.Select the top face of the base plate and click Create Sketch  
   
   2.Draw a rectangle for the vertical column with a width of 40 mm positioned centrally, extending up to a height/depth reference of 32 mm. 

   <img width="932" height="526" alt="Screenshot 2026-10-24 203344" src="https://github.com/user-attachments/assets/4dde67c2-eaab-48cc-9b4e-09f4b3a9ae5e" />

   3.Click Finish Sketch. 
   
   4.Press E (Extrude), select the rectangular profile, and extrude it upwards by 32 mm  
   
   5.Apply Chamfer in Two Distances Mode:  
		● GO to the top toolbar and navigate to Modify > Chamfer. 
		● Click on the specific edge(s) of the vertical column where the chamfer needs to be applied.  
		● In the Chamfer dialog box, change the Type dropdown selection from Equal Distance to Two   Distances.  
		● Enter the required Distance 1 and Distance 2 values according to your specification, and click 0K.

 <img width="773" height="667" alt="Screenshot 2026-10-24 203400" src="https://github.com/user-attachments/assets/10fa2c39-67ad-4577-a960-edce169ce56f" />

<img width="722" height="697" alt="Screenshot 2026-10-24 203426" src="https://github.com/user-attachments/assets/6ded9621-d561-4d3a-b1a6-313a8a29ab3a" />

Step 3: Modeling the Horizontal Extension Arm  
	
   1. Select the front vertical face of the column and click Create Sketch.  

   2. Draw the extension arm profile with a width of 32 mm and a thickness of 10 mm, extending outward by 32 mm. 

<img width="723" height="790" alt="Screenshot 2026-10-24 203445" src="https://github.com/user-attachments/assets/ecc8f5c7-c1ef-40f0-8eda-93b9bc3bcc83" />

   3. Click Finish Sketch.   

   4. Press E (Extrude), select the profile, and extrude it to form the connecting arm. 

<img width="727" height="542" alt="Screenshot 2026-10-24 203458" src="https://github.com/user-attachments/assets/cac148aa-adf0-4697-b878-5e6ec93812fa" />

Step 4: Modeling the Top Cylindrical Boss and Through-Hole  
    
   1. Select the top face of the horizontal extension arm and click Create Sketch.  

   2. Draw a circle with a diameter of 30 mm.  

   3. Click Finish Sketch, press E (Extrude), and extrude it upwards by 10 mm to form the cylindrical boss  

   4. Select the top face Of this newly created cylinder and click Create Sketch  

   5. Draw a concentric inner circle with a diameter of $20 mm 

<img width="722" height="537" alt="Screenshot 2026-10-24 203513" src="https://github.com/user-attachments/assets/bd84acf6-2ad2-4aa9-8457-be4bd546b849" />

   6. Click Finish Sketch, press E (Extrude), and drag the profile downward through the component to create the through-hole (Cut operation). 

<img width="731" height="617" alt="Screenshot 2026-10-24 203524" src="https://github.com/user-attachments/assets/f9b1d2d3-9b4a-426a-a440-08fd836362af" />

Output:

<img width="732" height="682" alt="Screenshot 2026-10-24 203541" src="https://github.com/user-attachments/assets/41550025-4b73-4a28-a3ab-e629c6ba0e28" />

<img width="1061" height="823" alt="Screenshot 2026-10-24 200439" src="https://github.com/user-attachments/assets/98ecd0fb-ac33-478d-8eeb-0604dd78e1c2" />

## RESULT: 
Thus, the 3D model is created from given isometric drawing.


