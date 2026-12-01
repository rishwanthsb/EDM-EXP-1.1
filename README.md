# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE

Step 1: Preparing the Workspace and Reference Axes

1. Set the drawing units to millimetres (mm) and maintain a precision of 0.00.

2. Draw a vertical centreline along the main axis of symmetry.

3. Draw the necessary horizontal reference lines from the origin:
   - Position the top circle centre 65 mm above the central axis.
   - Place the middle lower horizontal reference line 26 mm below the central axis.
   - Locate the bottom circle centre 24 mm below the middle horizontal reference line, resulting in a position 50 mm below the central axis.

<img width="393" height="630" alt="Screenshot 2026-12-01 105242" src="https://github.com/user-attachments/assets/44cb7317-ac3a-4f83-a052-09dffe17fec7" />


Step 2: Developing the Central Profile

1. Draw two reference circles from the main origin: an inner circle of Ø40 mm (R20 mm) and an outer pitch circle of Ø66 mm (R33 mm).
2. Construct the internal circular cutouts with a radius of R6 mm.

3. Distribute the R6 mm semicircular cutouts equally around the central profile by applying a Polar Array with 6 items.

4. Remove the unnecessary arc portions using the Trim command to form the required continuous internal star/spline profile.

<img width="412" height="542" alt="image" src="https://github.com/user-attachments/assets/6131ad04-2431-49b4-831f-7a20e6ed5275" />



Step 3: Forming the Outer Lugs and Circular Ends

1. Top Lug: At a position 65 mm above the centre, draw an inner hole of Ø20 mm (R10 mm) and an outer boundary circle of Ø32 mm (R16 mm).

2. Bottom Centre Lug: Along the vertical centreline, 50 mm below the main centre, construct an inner hole of Ø10 mm (R5 mm) and an outer arc of Ø20 mm (R10 mm).

3. Left and Right Lower Lugs: Position their centres 47 mm on either side of the vertical centreline and 26 mm below the main centre. On the left side, provide an inner hole of R7 mm and an outer curve of R10 mm. On the right side, create an outer curve of R10 mm with a symmetrical arrangement.
<img width="368" height="560" alt="image" src="https://github.com/user-attachments/assets/f0e1d0ec-12a4-4fbd-9238-3355ddfcaba7" />



Step 4: Constructing Connecting Tangent Arcs and Fillets

1. Upper Outer Curves: Join the outer boundary of the top lug with the central profile using concave arcs of R64 mm on both sides through the Tangent-Tangent-Radius (TTR) Fillet method.

2. Lower Outer Tangent Arcs: Form the connecting fillets between the central body and the lower side lugs, using R20 mm for the left-side transition and R10 mm for the right-side transition.

3. Draw the lower connecting arc between the bottom centre lug and the lower side lugs with a radius of R20 mm.

Step 5: Trimming and Adding Dimensions

1. Apply the Trim command to eliminate construction lines, overlapping arcs and unnecessary internal geometric portions.

2. Insert centre lines for all circular holes.

3. Include all the specified dimensions: Ø20, Ø32, Ø40, Ø66, R64, R20, R10, R7, R6 and the linear measurements 65, 26, 24 and 47 mm.

## SKETCHES
![image](https://user-images.githubusercontent.com/113594316/198208087-87ed794e-5f1c-4583-82e0-f29699dfc305.png)

## OUTPUT
<img width="801" height="550" alt="image" src="https://github.com/user-attachments/assets/c1d6b98d-87e9-4d35-b64a-d2054d2ae7ce" />
<img width="512" height="520" alt="image" src="https://github.com/user-attachments/assets/f8b17b54-9619-4753-8808-f4a6e465ad6a" />




## RESULT
Thus the given 2D MECHANICAL sketch is created and drafted using fusion 360 tool.
