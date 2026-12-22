<h1 align="center">Robotic Microinjection of Zebrafish Embryos V1</h1>

<p align="center">
  Vision-guided robotic platform that locates zebrafish embryos, aligns a glass
  micropipette on each viable one, detects the instant of contact from the image,
  and triggers the injection — then moves on to the next embryo.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.11-blue" alt="Python 3.11">
  <img src="https://img.shields.io/badge/vision-YOLO%20segmentation-orange" alt="YOLO segmentation">
  <img src="https://img.shields.io/badge/GUI-PyQt5-green" alt="PyQt5">
  <img src="https://img.shields.io/badge/hardware-Basler%20%7C%20Arduino-teal" alt="Hardware">
</p>

<p align="center">
  <sub><b>CONTRIBUTORS</b></sub><br>
  <b>Alioune Badara Diouf</b> — platform design, vision pipeline, control software and firmware<br>
  <b>Louis Enee-Ratinier</b> — assistant engineer; preparation of the biological samples and of the
  injection solutions at the working volumes, and loading of the micropipettes<br>
  <sub>ISIR (UMR 7222) · IBPS zebrafish platform — Sorbonne University</sub>
</p>

<table align="center">
  <tr>
    <td align="center" colspan="2"><img src="docs/media/sample_preparation.gif" width="700" alt="Four steps of sample preparation: embryo collection, solution preparation, capillary loading, mounting"></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><sub><b>Before every run.</b> Eggs collected and staged, injection mix diluted and metered to the working volume,<br>capillary back-filled, loaded pipette mounted — the preparation carried out by assistant engineer <b>Louis Enee-Ratinier</b><br>(IBPS zebrafish platform), without which the automated runs below have nothing to inject.</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/media/injection_demo.gif" width="420" alt="Automated injection run"></td>
    <td align="center"><img src="docs/media/post_injection_fluorescence.gif" width="260" alt="Fluorescence in injected embryos"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Automated run.</b> Embryos held in a row; the system tracks the<br>pipette tip, injects each viable embryo, and skips the ones already done.</sub></td>
    <td align="center"><sub><b>After injection.</b> Fluorescent tracer inside<br>the injected embryos confirms delivery.</sub></td>
  </tr>
</table>

> Research code developed at **ISIR (UMR 7222), Sorbonne University**, as part of
> work on automated handling of zebrafish embryos.

## The bench

<p align="center">
  <img src="docs/media/bench_setup.jpg" width="620" alt="The injection bench: laptop running the PyQt interface, XY stage, digital microscope, glass capillary and ring light">
</p>

<p align="center">
  <sub>The working setup. Left, the operator interface with the live view and the<br>
  injection telemetry; right, the motorised stage carrying the pipette holder,<br>
  the microscope and the ring-lit dish where the embryos sit.</sub>
</p>

## Sample preparation

The robot only handles the second half of the job. Everything it injects has to be
prepared at the bench first: the eggs are collected and staged, the dead ones are
taken out, the injection mix is diluted to the right concentration and metered to the
working volume, and the glass capillary is back-filled with it, tip first and free of
bubbles. Only then is the loaded pipette mounted on the injector and the run started.

This part of the workflow is carried out by **Louis Enee-Ratinier** (IBPS zebrafish
platform, Sorbonne University).

<p align="center">
  <img src="docs/media/sample_preparation.png" width="760" alt="Four steps of sample preparation: embryo collection, solution preparation, capillary loading, mounting">
</p>

<p align="center">
  <sub>The four preparation steps that precede every run — animated version at the top of this page.</sub>
</p>

| Step | What is done | Why it matters to the robot |
|---|---|---|
| 1. Embryo collection | Eggs collected, staged, dead ones removed, laid out in the holding dish | Decides how many usable targets a run actually has |
| 2. Solution preparation | Injection mix diluted to concentration and metered to the working volume, with a phenol red tracer | The tracer is what makes delivery visible afterwards |
| 3. Capillary loading | Pulled capillary back-filled with the prepared mix, no bubble at the tip | A bubble at the tip means the injection profile delivers nothing |
| 4. Mounting | Loaded pipette clamped in the injector holder, tip brought into the field of view | Sets the home angle the injector retreats to after each injection |

## Why it is hard

Microinjection into a zebrafish embryo is done by hand, one embryo at a time, by a
trained operator. The embryos are about 1 mm across, translucent, randomly oriented,
and some are dead. The operator knows the needle has reached the embryo by watching
the membrane deform — a visual cue, not a force reading.

This platform automates that loop: it decides which embryos are worth injecting,
drives the stage so the tip reaches them, recognises contact from the image, and
triggers an injection modelled on an operator's gesture.

## How it works

```
Basler camera ──frames──> YOLO segmentation ──> pipette mask + embryo labels
                                │
                                ├─> pipette-tip tracking
                                ├─> embryo tracking
                                └─> contact classifier on a 64×64 patch
                                │
                     InjectionManager state machine
                                │
          ┌─────────────────────┴─────────────────────┐
          ▼                                           ▼
   StageController (XY, serial)             InjectorController (serial)
       Arduino stepper driver              Arduino stepper + AS5600 encoder
```

**Detection.** A YOLO segmentation model returns the micropipette mask and the
embryos, each labelled as viable (cytoplasm or yolk visible) or dead. Only viable
targets are queued; dead embryos and an operator-defined exclusion zone are skipped.

**Alignment.** The alignment module compares the direction from the tip to the
target with the pipette axis and drives the XY stage until the angular error falls
within an adaptive tolerance, which widens with the vertical offset.

**Contact detection.** Instead of a force sensor, a small classifier runs on a 64×64
patch centred on the tip and fires at 0.99 confidence — reproducing what the operator
sees. This is what triggers the injection.

**Injection.** The injector Arduino plays a short four-phase velocity profile on its
stepper, logs the commanded and measured speeds from an AS5600
magnetic encoder, then the pipette retreats to its recorded home angle.

**Memory.** The platform remembers embryos already injected, with a
timeout, so a target that drifts out of frame and back is not injected twice.

## Software modules

The platform is built as a set of Python modules around a central state machine:

| Module | What it does |
|---|---|
| Operator interface | PyQt5 application: live view, manual control, run/stop, injection telemetry |
| Vision | YOLO segmentation model, pipette-tip and embryo trackers, contact classifier |
| Injection | Alignment, state machine, injection-profile runner, exclusion zone, processed-embryo memory |
| Hardware | Basler camera, XY stage controller, injector controller |
| Firmware | Injector profile with AS5600 encoder feedback, XY stage driver (Arduino) |

Built on Python 3.11, a Basler camera with the pylon runtime, and two Arduino-driven
serial axes. The trained weights — a YOLO segmentation model and a contact
classifier — are not distributed.

### Source code

The source code of this platform is kept in a private repository, as the work feeds
an ongoing technology-transfer effort. It can be made available for review on
request — write to the address at the bottom of this page.

## Status

Research prototype. The code runs the full loop on the bench; it is not a validated
instrument and carries no medical or regulatory status.

## Team

**Alioune Badara Diouf** — R&D Engineer, Computer Vision & Robotics
ISIR (UMR 7222), Sorbonne University
*Platform design, vision pipeline, control software and firmware, integration.*
[badaradiouf101@gmail.com](mailto:badaradiouf101@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/alioune-badara-diouf-019036120)

**Louis Enee-Ratinier** — Assistant Engineer, IBPS zebrafish platform, Sorbonne University
*Biological sample preparation: embryo collection and staging, preparation of the
injection solutions at the working concentrations and volumes, and loading of the
micropipettes used in the runs shown here.*

The automated runs in this repository rest on that preparation work — the figure in
[Sample preparation](#sample-preparation) is the part of the workflow it covers.
