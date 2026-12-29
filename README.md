# HANNIBAL: live demo

**Open it: https://othmanayari049-wq.github.io/hannibal-demo/**

Most machines stop when they break. HANNIBAL works out what a damaged robot can still do, helps it adapt, and decides whether to go on, turn back, stop or hand over.

The site runs a physics simulation in your browser. Pick one of ten worlds, from the desert to the Moon, the seabed and orbit. Then break a leg, a wheel, a rotor, a wing surface or a thruster and watch what happens.

- Everything here is simulation. No real robot has been tested yet.
- Test results, including the cases it loses, are on the Research page of the site.
- The first visit downloads several megabytes. A computer with a graphics card gives the smoothest picture.

This repository holds only the built website. The source code is in a private repository.

Mohamed Othman Ayari, Computer Engineering, Qatar University.

## Train my robot

Choose **Train my robot** on the home page or [open the training arena](https://othmanayari049-wq.github.io/hannibal-demo/#train).

- **Live physics** lets you inject faults and see the simulated response. **Compare controllers** runs the planner and the neural policy side by side.
- **Watch earlier runs** shows recorded training. Under **Which controller should I use?**, choose a slope to compare the original Scout and two fine-tuned policies across eight conditions.
- **Save training plan** exports settings for the server edition. GitHub Pages runs the browser simulator. Starting a new learning job and continuing it after the tab closes require the separate training server.

## Third-party parts
MuJoCo by Google DeepMind (Apache-2.0), three.js (MIT), and the fonts Barlow, Barlow Condensed, Cormorant Garamond and JetBrains Mono (SIL Open Font License 1.1). Licence texts are in `licenses/`.
