EX. No. 3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION


AIM:
To create a 3D model from given orthographic projection.

REQUIREMENTS:
Autodesk Fusion 360
Windows 10
16 GB of RAM (integrated graphics recommend 1 GB or more)
2.5 Mbps or faster download; 500 Kbps or faster upload

PROCEDURE:
1. New Design & Sketch Setup
 * Open Autodesk Fusion 360 and start a new design using File > New Design.
 * Select Create > Create Sketch on a primary reference plane (XY Plane or XZ Plane) to build the fork/clevis base profile.
<img width="477" height="691" alt="Screenshot 2026-11-18 091325" src="https://github.com/user-attachments/assets/cb29f4c4-17b0-4fc3-a38e-cd4e37b6829a" />


2. Clevis / Fork Base Sketch & Dimensioning
 * Use Line (L), 2-Point Rectangle (R), and Center Diameter Circle (C) to draw the U-shaped fork profile with 52 mm overall length, 32 mm total width/height, 11 mm arm thickness, and 16 mm inner gap/boss reference.
 * Draw the rounded end arc (R16 mm) and through-hole (Ø16 mm) at the left fork end using Center Diameter Circle (C) and Trim (T).
<img width="532" height="297" alt="Screenshot 2026-11-18 091413" src="https://github.com/user-attachments/assets/d1862d21-2c8d-4f1d-96ee-b52b9329814d" />

 * Apply Sketch Dimension (D) and constraints (Horizontal/Vertical, Tangent, Coincident, Equal) to lock the 52, 36, 32, 16, 11, R16, and Ø16 dimensions.

3. Extrude the Fork Body
 * Click Finish Sketch and select Create > Extrude (E) with Operation: New Body.
<img width="487" height="630" alt="Screenshot 2026-11-18 091554" src="https://github.com/user-attachments/assets/907df091-cb0d-49c5-b700-ca068f9f981b" />

 * Extrude the fork profile to 40 mm width, keeping the Ø16 mm hole open (or using Extrude > Cut / Create > Hole for the through-hole).

4. Create the Cylindrical Shaft / Pin Boss
 * Select the rear/right face of the fork block using Create Sketch.
 * Draw a circle with R9 mm (Ø18 mm diameter) using Center Diameter Circle (C) and lock its position with Sketch Dimension (D).

 * Click Finish Sketch and extrude the shaft by 32 mm using Create > Extrude (E) with Operation: Join.

5. Slot / Cutout & Finishing Details
 * Create a sketch on the required face using Create Sketch and use 2-Point Rectangle (R), Line (L), and Sketch Dimension (D) to add any remaining slot or internal cutout features shown in the orthographic views.
 * Apply Create > Extrude (E) with Operation: Cut to remove material, and use Modify > Fillet (F) or Modify > Chamfer where needed.
<img width="446" height="630" alt="Screenshot 2026-11-19 202015" src="https://github.com/user-attachments/assets/f3844fa7-c292-494c-ac4e-cf22595584c7" />


6. Verification & Saving
 * Verify all key dimensions (52, 40, 36, 32, 18, 16, 11, R16, R9, Ø16) using Inspect > Measure and Inspect > Section Analysis against the orthographic and isometric views.
 * Save the completed 3D solid model using Save (Ctrl + S).

OUTPUT:
<img width="601" height="446" alt="image" src="https://github.com/user-attachments/assets/22a7e2e5-156c-4159-acc0-b7add3015a82" />


RESULT:
<img width="1013" height="717" alt="Screenshot 2026-11-20 215358" src="https://github.com/user-attachments/assets/0a3ad19a-d33b-4390-878c-c64506a5494d" />

Thus, 3D model is created from orthographic projection.

