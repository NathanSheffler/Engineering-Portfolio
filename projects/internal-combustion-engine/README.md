# 3D Internal Combustion Engine Design & Motion Simulation

This SOLIDWORKS project explores how an engine assembly converts reciprocating piston motion into crankshaft rotation.

## Assembly
- Each piston moves along its cylinder axis and transfers motion through its connecting rod.
- Each rod pivots at the piston end and follows the offset crank journal at the crankshaft end.
- The crankshaft rotates about its main axis. In the assembly, its angular position determines where each linked piston sits in its travel.

## Components

| Component | Assembly connection | Motion |
| --- | --- | --- |
| [Pistons](components/pistons/README.md) | Connecting rod small end | Translate along the cylinder axes |
| [Connecting rods](components/connecting-rods/README.md) | Pistons and crankshaft journals | Pivot at both ends |
| [Crankshaft](components/crankshaft/README.md) | Connecting rod big ends | Rotates about its main axis |

## Validation
- Used SOLIDWORKS assembly mates and motion simulation to evaluate kinematics, component interaction, alignment, and functional fit.
- The component pages describe the mechanical interfaces and provide places to document the actual mate definitions, CAD revisions, and motion results as they are available.
