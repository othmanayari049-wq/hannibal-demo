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

Choose **Train my robot** or [open the fleet lab](https://othmanayari049-wq.github.io/hannibal-demo/#train). Choose one of 11 vehicles and a component.

- **Run fault test** compares HANNIBAL with adaptation disabled in matched simulations. Switch between the two views.
- **Test every part** shuts down one component at a time in separate trials.
- **Train detector** learns to distinguish normal, half-output and shutdown conditions from simulated telemetry. It gives an advisory prediction for a selected component. Existing controllers handle recovery.
- **Export model & trials** saves the results locally. Keep the lab open while it runs. The last completed study is saved when browser storage is available.
- **Walking policy · PPO** opens the quadruped arena. New persistent walking jobs require the separate training server.

The reference studies test the first component at standard load for eight seconds per run. Each vehicle has 12 training pairs and six held-out pairs. Vehicle survival does not establish mission success or hardware safety.

## Third-party parts
MuJoCo by Google DeepMind (Apache-2.0), three.js (MIT), and the fonts Barlow, Barlow Condensed, Cormorant Garamond and JetBrains Mono (SIL Open Font License 1.1). Licence texts are in `licenses/`.
