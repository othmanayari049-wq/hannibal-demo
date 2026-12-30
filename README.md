# HANNIBAL: live demo

**Open it: https://othmanayari049-wq.github.io/hannibal-demo/**

Most machines stop when they break. HANNIBAL works out what a damaged robot can still do, helps it adapt, and decides whether to go on, turn back, stop or hand over.

The site runs a physics simulation in your browser. Pick one of ten worlds, from the desert to the Moon, the seabed and orbit. Then break a leg, a wheel, a rotor, a wing surface or a thruster and watch what happens.

- Everything here is simulation. No real robot has been tested yet.
- Test results, including the cases it loses, are on the Research page of the site.
- The first visit downloads several megabytes. A computer with a graphics card gives the smoothest picture.

This repository holds only the built website. The source code is in a private repository.

Mohamed Othman Ayari, Computer Engineering, Qatar University.

## What you can do

| Page | What happens |
|---|---|
| **Test my robot** | Pick one of 11 machines, click a part, choose how it fails. Watch the same robot twice at the same moment: with HANNIBAL and without. "Test all parts" makes a table and a report you can save. |
| **Training centre** | Train a small model to name the failed part. It learns from flights computed in your browser, then sits an exam on 96 new flights against the estimator already on board. Watch its mistakes, save it, let it fly as an adviser. |
| **Mission control** | Whole missions in ten worlds. HANNIBAL goes on, turns back, stops or hands over. |
| **Research** | All results, including the ones that went against us. |

The label at the top says what you are seeing: LIVE SIMULATION, LIVE TRAINING, EVALUATION or REPLAY.

The site has no server and no account, and sends nothing about you anywhere. A few settings stay in your own browser. Use Chrome or Edge on a computer.

## Third-party parts
MuJoCo by Google DeepMind (Apache-2.0), three.js (MIT), and the fonts Barlow, Barlow Condensed, Cormorant Garamond and JetBrains Mono (SIL Open Font License 1.1). Licence texts are in `licenses/`.
