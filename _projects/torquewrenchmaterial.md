---
layout: project
title: Torque Wrench Analysis and Iteration
description: Engineering Materials Analysis
#image: /assets/images/pw-eng-view.png

---

##1) Baseline Design

Hand Calculations:

<object data="{{ '/assets/MaterProj.pdf' | relative_url }}" type="application/pdf" width="100%" height="800px">
  <p>Your browser does not support PDFs. <a href="{{ '/assets/MaterProj.pdf' | relative_url }}">Download the PDF</a> instead.</p>
</object>

Results:

Shaft:

Max Stress: 35.56 ksi

Deflection: 0.421 in

Fillet:

Max Stress: 75.3 ksi

The baseline design fails on shaft deflection, shaft crack growth safety factor, and fillet fatigue saftey factor

ANSYS:

Shaft:

![]({{ "assets/images/AnsysHandle.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 600px"}
![]({{ "assets/images/AnsysDeflection.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 600px"}

Max Stress: 35.56 ksi

Deflection: 0.421 in

Handle:

![]({{ "assets/images/AnsysBug.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 600px"}

This value is almost an order of magnitude off! Why?

Clamping the entirety of the drive means the fillet, a simulated surface with real deformation, is joined to the clamped drive, an ideal surface with no deformation. The top edge of the filet transitions between the two regions, creating a stress singularity that wouldn't exist in real life. The solution here is to only clamp the top face of the drive.

![]({{ "assets/images/AnsysFillet.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 600px"}

Well, that's closer to our hand calculated value.

Max Stress: 80.7 ksi

2) Design iteration