# Robot assembly PoC simulations

Interactive 3D episodes of contact-rich robot assembly, served with GitHub Pages:

- [`cabinet/`](cabinet/): two UR5e assemble an electrical cabinet lying on its back. One sets a DIN rail while the other screws it down, each snaps a device onto the rail, then they push three ferruled wires into push-in terminals and lay them through the cable ducts. A wire processing machine beside the cell cuts, strips, crimps and prints each wire and ejects it into a handover guide for the robots.
- [`cable-harness/`](cable-harness/): two UR5e build a Y-shaped cable harness. They pick wires that a wire processing machine beside the cell cuts, crimps and ejects into a handover guide, estimate each contact's roll with a D405 wrist camera, and insert the contacts into housings A, B and C with spiral search.
- [`snap-fit/`](snap-fit/): bin picking with a Zivid wrist camera, then snap-fit cover assembly with tilt-and-touch placement.
- [`capacitor/`](capacitor/): touch-calibrated THT capacitor insertion with a UR5 and a Robotiq 2F-140.

Each page is a single self-contained `index.html` built on three.js r128, with the robot meshes beside it. There is no build step. To run locally, serve the folder with any static server, for example `python3 -m http.server`, and open `http://localhost:8000/`.

## Licences

- UR5 and UR5e visual meshes: ROS-Industrial universal_robot (`ur_description`), BSD.
- Robotiq 2F-85 and 2F-140 meshes: ROS-Industrial robotiq, BSD, © 2013 ROS-Industrial.

See `NOTICE.txt` and `LICENSE.txt` in each model folder. three.js is MIT. Parts, fixtures and feeders were designed for these demos.
