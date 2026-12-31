# HANNIBAL: live demo

**Open it: https://othmanayari049-wq.github.io/hannibal-demo/**

Most machines stop when they break. HANNIBAL works out what a damaged robot can still do, helps it adapt, and decides whether to go on, turn back, stop or hand over.

| On the site | What you can do |
|---|---|
| **Test my robot** | Pick one of 11 machines, break a part, watch it with and without HANNIBAL side by side. Test all parts and save the report |
| **Add my robot** | Build your own drone with 4 to 12 motors, copy one of ours, or open a file. Check it, break it, train a model for it, take it with you |
| **Training centre** | Train a small network to find the broken part, live in your browser. Close the page and continue later. It sits an exam on flights it has never seen. Save the model |
| **Hardware & Integration** | Download the onboard program, check your own flight log, see what is tested and what is not |
| **Mission control** | Ten worlds, from the desert to orbit |
| **Research** | Methods and results, including the cases it loses |

## The onboard program
`hannibal-edge` runs on a robot's own Linux computer, without this site and without internet. It reads a recording or live sensor lines and names a weak motor or thruster. It only listens: it cannot arm, steer or change anything. It gives the same verdict as the site in 1,000 of 1,000 simulated flights.

## What is not proven
- **Your own robot:** drones with 4 to 12 motors work, in simulation. Files of legs, wheels and arms are shown and checked, but do not move.
- A model of your own is not always better. On 40 ordinary drones it brought no proven gain over the general one, on 30 unusual ones almost three points. The site advises you by the shape.
- The robots are simulated. **No physical robot, and no Jetson board, has run HANNIBAL.**
- On 83 public recordings of one real small drone the program was right in 99.4% of the questions, with a weak motor emulated in the log. No motor really failed. A simple physics rule reached 97.0%.
- In 57 minutes of real healthy flight it blamed no motor. That is one small drone, indoors. Losses under 25% are mostly not named.
- Two failures at the same moment are often mistaken.

The label at the top says what you are seeing: LIVE SIMULATION, LIVE TRAINING, EVALUATION or REPLAY. The site has no server and no account, and sends nothing about you anywhere. Your drones, models and logs stay on your computer. Use Chrome or Edge on a computer.

The first visit downloads several megabytes. A computer with a graphics card gives the smoothest picture. This repository holds only the built website; the development repository is private.

No licence has been chosen for HANNIBAL's own code yet. All rights reserved.

Mohamed Othman Ayari, Computer Engineering, Qatar University.

`build.json` lists the versions and checksums of this build.

## Third-party parts
MuJoCo by Google DeepMind (Apache-2.0), three.js (MIT), and the fonts Barlow, Barlow Condensed, Cormorant Garamond and JetBrains Mono (SIL Open Font License 1.1). One example flight comes from NanoBench by Syed Izzat Ullah and José Baca (BSD 3-Clause). Licence texts are in `licenses/`.
