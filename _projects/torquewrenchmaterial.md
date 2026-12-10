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

![]({{ "assets/images/AnsysHandle.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}
![]({{ "assets/images/AnsysDeflection.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}

Max Stress: 33.694 ksi

Deflection: 0.425 in

Handle:

![]({{ "assets/images/AnsysBug.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}

This value is almost an order of magnitude off! Why?

Clamping the entirety of the drive means the fillet, a simulated surface with real deformation, is joined to the clamped drive, an ideal surface with no deformation. The top edge of the filet transitions between the two regions, creating a stress singularity that wouldn't exist in real life. The solution here is to only clamp the top face of the drive.

![]({{ "assets/images/AnsysFillet.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}

Well, that's closer to our hand calculated value.

Max Stress: 80.7 ksi

The FEM normal stress and deflection are close to the calculated normal stress and deflection, with errors of -5.25% and 0.94% respectively. The most likely sources of error are our clamped assumption and mesh model precision.

The max fillet stress has a larger error of 7.17%, which is still decent. Here, the possible sources of error include the difference in clamped assumptions between hand and FEM calculations, mesh model precision, and the hand calculation's cylindrical approximation.

2) Design iteration

Note that almost every design possible fails to have the requisite factors of safety for the fillet, as the drive stress is defined by the drive's cross section and torque applied. Even expensive specialized steels like Maraging 300 can't fulfuill the fillet fatigue safety factor. As such, the final design only takes into account the shaft requirements.

Our steel of choice is AISI 4340, oil quenched & tempered at 425°C, a ductile steel with the following parameters:

![]({{ "assets/images/Granta4340A.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}
![]({{ "assets/images/Granta4340B.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}
![]({{ "assets/images/Granta4340C.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}

All calculated values will use the low end numbers, except for price:

Young's Modulus: 29.7e+06psi

Poisson's Ratio: 0.285

Tensile & Compressive Yield Strength: 178 ksi

Fatigue Strength (N = 10000): 89.8 ksi

Fracture toughness: 71.9 ksi in^0.5

Density: 0.282 lb/in^3.

Price per unit lb: $0.889

![]({{ "assets/images/FusionWrench.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}

The final design has dimensions of L = 21.4 in, h = 0.46 in, b = 0.38 in, with a deflection of 1.00 in, a max principle stress of 44.8 ksi, and safety factors X_o= 4.09, X_K = 4.16,m and X_S: 2.06. ANSYS numbers generally agree with the hand calculated numbers, although the max principle stress is slightly lower at 43.5 ksi.

![]({{ "assets/images/AnsysLayoutF.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}

![]({{ "assets/images/AnsysDeflectionF.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}

![]({{ "assets/images/AnsysHandleF.png" | relative_url }}){: .aligned-image-r style="text-align: center;width: 800px"}

I again used a path along the handle to find the max normal stress, both to avoid the bug I previously described and because I'm ignoring the driver head.

The wrench weighs 1.05lbs, with a material price of $1.37. 4340 steel is recyclable, and has a machining speed of 34 sfm, which is good for high-strength steels, but slow compared to aluminum. For ease of manufacturing, the wrench should be machined, and THEN annealed after.

However, 4340 falls short in corrosion resistance, and so would need zinc-nickel plating or a black oxide coating.

2.2 Reflection
This design would clearly be just a first step. A lot of other factors would come into the
process and a lot to know. Address the questions below with a few lines for each question.

1. What other environmental, economic, safety or aesthetic factors would you consider in
a design that you were going to manufacture and sell?

  A design that would be manufactured and sold would need to be produced economically at scale, and without causing excessive harm to the environment. While machining can be done at scale, other methods like impression die forging or press and sinter can produce parts much more quickly. Additionally, some of the component elements in 4340 can be hazardous in particulate form, or turn into hazardous vapors when improperly welded.

  There would also have to be changes to the design for safety and usability. For example a rubberized handle would not only provide a comfortable grip, but also help prevent the tool from slipping out of one's hands and dampen vibration. A polished finish and rounded edges would improve the appearance of the wrench. Additionaly, a fixed torque gauge must be installed to show the amount of torque applied by the tool.

2. What additional information, knowledge and skills would you need to acquire to fully
design, cost and manufacture such a torque wrench?

  Additional information that would be necessary for full production include testing standards for torque tools, and knowledge of manufacturing processes, supply chains, regulations, and quality control. Proper fatigue analysis with a real model, instead of our simplification, would also be necessary.
  
  Additionally, while the metal cost is only $1.37, there are many other costs, from transport to other materials, as well as power, water, and fuel costs, and the overhead cost for the production line.

3. Beyond Google searching and AI queries, and if your job depended on it, how would
you go about acquiring the requisite knowledge and skills and where might you find
needed information?

  a) Asking more experienced co-workers would be my first choice, as they probably have more real-world experience and would know the general steps that I should take, as well as field-specific things that are not commonly known.
  
  b) Consult manuals, like for ISO or ASTM standards, as well as handbooks like the ASM handbook, textbooks, and spec sheets.
 
  c) Take short courses, attend professional society meetings (such as ASME), and join design reviews to learn from mistakes.

4. As you consider the above questions, why do you think that lifelong learning is es-
sential for engineers? How do you envision yourself approaching continuous learning
throughout your career?

  In order to operate effectively, engineers must constantly adapt to the challenges at hand, often dealing with technologies that are emergent and untested or technologies that have been around for decades, with minimal support. We face a constant stream of these challenges, in addition to any regulatory, social, and financial obstacles along the design path. Lifelong learning helps us to overcome these hurdles.

  I would like to go to graduate school, and then into industry or academic research. Research in particular is a conducive environment to lifelong learning, as it builds upon our existing knowledge to discover new phenomenon, often in hyper-specialized fields.