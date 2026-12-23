# Elion Staples

Dual-degree student in Biomedical Engineering and Robotics Engineering at
Worcester Polytechnic Institute, graduating in 2028. Most of what's here is
biomedical instrumentation and robotics, plus a few things for the browser and
some interactive fiction.

## Biomedical instrumentation

- **[Neonatal warming and temperature monitor](https://github.com/elistaples4466-svg/neonatal-warmer)**:
  a heated swaddle pad with an armpit sensor and closed-loop control, run from
  a USB-C power bank, for health centers in rural Nigeria that lack incubators
  and steady power. BME 3300 team design project, built and bench tested. It
  still needs a hardware heater cutoff, so it isn't ready to use on a baby.
- **[ECG acquisition system](https://github.com/elistaples4466-svg/ecg-daq)**:
  a single-lead ECG (AD623 front end and an Arduino) with a Python pipeline
  for beat detection, heart rate and HRV. The QRS detector scores 99.87%
  sensitivity and 100% positive predictivity on MIT-BIH record 100.
- **[Plane-wave ultrasound beamforming](https://github.com/elistaples4466-svg/us-beamforming)**:
  a pulse-echo simulator for a linear array and a delay-and-sum beamformer
  with coherent compounding, checked against the textbook resolution formulas.
- **[Myo-Hand](https://github.com/elistaples4466-svg/myo-hand)**: a 3D-printed
  prosthetic hand and forearm with six degrees of freedom, controlled by
  surface EMG. Designed in SolidWorks.

## Robotics and hardware

- **[Pivot](https://github.com/elistaples4466-svg/pivot-rcm)**: a desktop
  surgical robot whose linkage gives a mechanical remote center of motion,
  with teleoperation on top (motion scaling, clutching, tremor cancellation).
  Tested in simulation; the physical build is next.
- **[6-DOF cycloidal camera arm](https://github.com/elistaples4466-svg/cyclo-arm)**:
  a cycloidal drive in every joint, with a disc profile generator that exports
  to SolidWorks, the arm's kinematics and the torque budget.
- **[Wren-8](https://github.com/elistaples4466-svg/wren8)**: an 8-bit
  microcoded computer built from 74HC logic, with its own assembler, microcode
  generator and cycle-level emulator. Toolchain done; hardware build in
  progress.

## Apps and tools

- **[Folio](https://github.com/elistaples4466-svg/folio)**: a Letterboxd-style
  book tracker in React. [Live](https://elistaples4466-svg.github.io/folio/)
- **[Singularity](https://github.com/elistaples4466-svg/singularity)**: a black
  hole you can orbit in real time, with every pixel ray-traced through
  Schwarzschild spacetime in WebGL2.
  [Live](https://elistaples4466-svg.github.io/singularity/)
- **[Origami Simulator](https://github.com/elistaples4466-svg/origami-sim)**: a
  step-by-step folding guide and a 3D paper folding sandbox.
  [Live](https://elistaples4466-svg.github.io/origami-sim/)
- **[Python + Arduino tracker](https://github.com/elistaples4466-svg/python-arduino-curriculum)**:
  my self-study plan, two tracks that meet at data acquisition.
  [Live](https://elistaples4466-svg.github.io/python-arduino-curriculum/)

## Games and interactive fiction

- **[Arcane Knight](https://github.com/elistaples4466-svg/arcane-knight)**: one
  game idea built three ways (2D platformer, 3D, isometric dungeon).
  [Play](https://elistaples4466-svg.github.io/arcane-knight/)
- **[The Nether Gloss](https://github.com/elistaples4466-svg/nether-gloss)**: an
  ergodic hypertext you read by going down a stair of commentaries.
  [Read](https://elistaples4466-svg.github.io/nether-gloss/)
- **[GILT](https://github.com/elistaples4466-svg/gilt)**: interactive fiction
  laid out as a museum catalogue, about a collector and Napoleon's death mask.
  [Read](https://elistaples4466-svg.github.io/gilt/)

## Internship

- **MedTechIn**: portable ultrasound devices. That work stays with the lab, so
  there's no code from it here.

## Tools

Python, C, C++ (Arduino), Rust, C#, JavaScript and React. SolidWorks and
AutoCAD. Arduino, Teensy and ESP32. Signal processing.

I speak English, Portuguese, Spanish and Patois.

Many of these projects were built with help from Claude (Anthropic), and each
README says so.
