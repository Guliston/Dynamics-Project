# Dynamics-Project


**Author:** Guliston Alinazarova


**Date** December 12th, 2026


[Trebuchet Simulation](https://grabcad.com/library/counter-weight-trebuchet-solidworks-2025-model-1)
(Apologies for some reason I was unable to download the GrabCAD file but this link directs to the model I am referencing and I will be trying as best as possible to describe the motion I am analyzing through my own rough model of the central parts)

##Introduction 
A trebuchet is a mideival weapon that was used primarily in seige warfare. The specific type discussed in this report is a counterweight trebuchet which uses a large weight on the shorter end of a leaver beam, which when dropped leads the longer arm to swing upward before stopping, then deploying the payload which would have been connected on that arm via a sling. This counterweight converts the gravitational potential energy as it falls into the kinetic energy of the projectile. 

I chose this as my rigid body system because it is a multi body chain with the central arm carryign the hinged arm and the arm carrying the hinged counterweight. The motion of the parts is similar to that of a double pendulum. Additionally its motion is planar, happening strictly in the z axis and thus lending itself easily to analysis. My choice was also slightly motivated by a widespread (although now outdated) internet joke comparing comparing the efficacy of a trebuchet and a catapult. 

**Files** see the /cad folder 


Pick some points (at least 2) on the rigid body and assign frames. Explain why you chose those particular points of interest. 

Extract the dynamics of the system in the form of position, velocity, acceleration or any corresponding suitable form (angular velocity, momentum, etc.)

Using any simulation tools, create a visual representation of the motion of your selected system, at least around 1 axis. Make it as similar as possible to the actual motion of that system.

Create a GitHub repo that will include your CAD design, code, and a short report on what you did. The GitHub link should be the only thing you submit, which should include everything.
