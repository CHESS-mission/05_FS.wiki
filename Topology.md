`WorkInProgress`

> TODO
> * Clear explanation on current implementation progress
> * Explain components roles
> * Explain [Project & Deployment](thttps://nasa.github.io/fprime/UsersGuide/user/proj-dep.html)

## F' Reference topology

The following diagram presents the [F' Ref Topology](https://github.com/nasa/fprime/tree/devel/Ref). It is an example of an application containing F' core component (in Blue) with custom Ref components (in Green). 

Check the [F' Getting started tutorial](https://nasa.github.io/fprime/Tutorials/GettingStarted/Tutorial.html) for a better hands on to F´ with this topology.

Orange components are the ones added during [F' tutorials](https://nasa.github.io/fprime/Tutorials/README.html): [Math tutorial](https://nasa.github.io/fprime/Tutorials/MathComponent/Tutorial.html) and [Gps tutorial](https://nasa.github.io/fprime/Tutorials/GpsTutorial/Tutorial.html).

![FS - F' topology - Ref](https://github.com/CHESS-mission/05_FS/blob/master/doc/img/Topology-Ref.png)
*Click [here](https://raw.githubusercontent.com/CHESS-mission/05_FS/master/doc/img/Topology-Ref.svg) for a better resolution (SVG)*

## CHESS FS Topology

### Overview

The CHESS Topology is based on the Ref one. Each payload is handled by a F' component and connected to a specific driver depending on payloads communication requirements. The following diagram presents the design of the final implementation for the CHESS FS.

**At this day, only the EPS and ADCS components have been implemented. Their corresponding drivers are over IP in order to connect them to software simulators.**

![FS - F' topology - overview](https://github.com/CHESS-mission/05_FS/blob/master/doc/img/Topology-Overview.png)
*Click [here](https://raw.githubusercontent.com/CHESS-mission/05_FS/master/doc/img/Topology-Overview.svg) for a better resolution (SVG)*

### Full topology

The following diagram presents the full CHESS Topology thought for the final flight software implementation. 

![FS - F' topology - CHESS](https://github.com/CHESS-mission/05_FS/blob/master/doc/img/Topology-CHESS.png)
*Click [here](https://raw.githubusercontent.com/CHESS-mission/05_FS/master/doc/img/Topology-CHESS.svg) for a better resolution (SVG)*


### PUS support 

Current flight software can be run with or without PUS support. Previous diagrams do not present PUS usage. When enabled, the connection between the GroundInterface component and the TlmChan & ActiveLogger components slighty differs. Furthermore, a PUS stack is added in the GroundInterface and the TlmChan component.

![FS - F' topology - PUS VS GDS](https://github.com/CHESS-mission/05_FS/blob/master/doc/img/Topology-PUS.png)

*Click [here](https://raw.githubusercontent.com/CHESS-mission/05_FS/master/doc/img/Topology-PUS.svg) for a better resolution (SVG)*

