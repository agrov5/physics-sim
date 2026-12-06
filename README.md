# Particle Accelerator Lab

An interactive 3D synchrotron simulator built for an SPH4U (Grade 12 Physics) Fields unit project:
**"Best or Worst Human Invention: Particle Accelerators."**

**Live demo:** open `index.html`, or visit the GitHub Pages site for this repo.

## What it does
- **Accelerate**: a 3D synchrotron ring. An RF cavity's electric field adds energy each lap (W = qΔV); dipole magnets supply the centripetal force (qvB = mv²/r) and must ramp up as the particle speeds up (B = mv/qr).
- **What goes wrong**: wrong magnetic field (beam drifts into the wall), gravity on heavy charged objects (oil drop, dust), and air in the beam pipe (collisions scatter the beam). Each failure is drawn with a dashed predicted path.
- **Collide**: elastic and inelastic collisions, measuring particle tracks in a magnetic field (p = qBr), and Rutherford-style scattering through an electric field.
- **Connections**: one particle followed through 12 linked formulas, plus a gravitational / electric / magnetic field comparison.

## Physics
Uses only the SPH4U formula sheet: kinematics, dynamics, momentum, work and energy, circular motion, and gravitational, electric and magnetic fields. Speeds are kept under 10% of the speed of light, where these formulas are accurate.

Single self-contained HTML file; no build step.
