# VLPS: three-camera live Gaussian Splatting on a phone, fused live with a PC

**vloop lab project scan** · by Valeriu Petrut Viasu (vloop), Romania · contact: viasupetrut@gmail.com
Public technical disclosure, first published 21 December 2026 · [Română](README.ro.md) · [Web page](https://vloopy.github.io/VLPS-technology/)

VLPS is an Android app ([public on Google Play](https://play.google.com/store/apps/details?id=ro.vloopy.vlps) since 26 December 2026) that scans the world into a
3D Gaussian Splatting scene in real time, on the phone, over the live camera (AR), and then turns the scan
into a playable audiovisual instrument. A companion Windows program, **VLPS Trainer**, trains the scan to
high quality on an NVIDIA graphics card and, while scanning, works **live together with the phone**.

This page describes how it works, so that the approach and its date are on public record. It contains no
source code; the app and its code remain the author's.

**Videos** (real scans as FILM SCAN, made by VLPS Trainer: above, the map in which each camera's points arrive; below, what the phone saw):
[walking through a supermarket](docs/film-scan.mp4) (with sound) · [a small shop](docs/film-shop.mp4) · [a street outside, tele points far ahead](docs/film-street.mp4)

[![FILM SCAN](docs/film-scan.jpg)](docs/film-scan.mp4)

---

## 1. Three back cameras working at once, during AR tracking

Phones with several back cameras normally let an app use one of them at a time while AR tracking runs.
VLPS runs **all three** during a scan ("Take a walk" mode), each with its own job:

| Camera | Job |
|---|---|
| **Main (1×)** | Runs ARCore: the phone's position and direction at every moment (6-DoF pose), plus measured depth and colour for everything within a few metres. |
| **Ultrawide (0.6×)** | Sees far to the left and right of the main view, so what lies beside the walked path enters the scan too. Its picture is straightened (lens distortion corrected, with the correction chosen by an automatic A/B test of the match against the main image) and registered onto the main camera's geometry, so its pixels get poses from ARCore. |
| **Tele (3×)** | Sees the middle third three times bigger: far things get three times the pixels. It reaches tens of metres ahead (up to ~30 m and beyond). |

On every keyframe the phone takes a picture with each camera **one after another on one shared AI thread**,
so the three never compete for the same hardware at the same instant. The ultrawide and tele frames are
tied to the ARCore pose of the nearest main frame by their timestamps and their fixed position on the
phone's body.

## 2. Far depth from a phone: AI seeds, then triangulation along the walked route

A phone's depth sensor (or ARCore's depth) stops at a few metres. VLPS gets far geometry from the tele:

1. **Monocular AI depth as seeds.** A depth network (Depth Anything V2, on the phone's NPU / GPU / CPU) runs on
   the tele picture. Its output is used only where the model still tells distances apart; those points
   are marked *provisional* and coloured slightly differently until confirmed.
2. **Tele–tele triangulation.** As the user walks, the same far detail is seen by the tele from two
   different places along the route. The two rays are intersected and the point is placed where they meet:
   a *measured* distance, not a guess (at 20 m with a 1 m step between pictures the error is about 10 cm).
   Triangulated points pin the provisional ones around them; the provisional ones are pulled onto the
   measurements as they arrive and are refined as the walker gets closer.
3. **The ground, sector by sector.** The space around the walker is split into angular sectors; for each,
   the ground height is found and accepted only after being found three times in a row at the same height.
   Far points falling near it are snapped onto it, and when a sector's ground is corrected, the points
   snapped earlier move with it (no stepped "terraces" on far flat ground).

## 3. Memory along the way: walking any distance

Only what is around the walker stays in memory. What is left behind beyond a set distance *along the walked
route* (not a sphere around the camera) is written to storage in small packets tied to points of the route,
a little at a time so the frame rate does not drop, and comes back when the walker returns near that part
of the route. Scans of any length fit on a phone.

## 4. Live fusion: the phone and a PC scanning together (PC FUSION)

While scanning, the phone connects to VLPS Trainer on a PC (USB cable through a reverse port, or Wi-Fi /
hotspot), over TLS with a certificate pinned at pairing. The PC becomes a second brain for the scan:

- **What the phone sends, per camera.** For each of the three cameras: the picture, its pose (from ARCore),
  a grid of viewing rays for that lens (so the PC never needs the lens model), and the phone's own sparse,
  measured depth for that view as a *prompt*. The main camera's picture is sent downscaled for depth; the
  ultrawide and tele as needed.
- **What the PC does.**
  - *Fine metric depth* for all three cameras with a prompt-guided depth model (Prompt Depth Anything),
    where the phone's measured depth anchors the network's output to real metres.
  - *Triangulation* across the cameras and across time (feature matching between views taken within a few
    seconds and 0.12–4 m apart).
  - *Route correction:* a slow drift of the phone's path is measured against the triangulated geometry and a
    small shift is sent back; the phone folds it into its pose so new points land in the right place.
- **What comes back.** Depth grids and points per camera, with flags saying which are measured,
  triangulated or only estimated. The phone draws them into the live scan at once.
- **Heavy mode.** When the walker moves fast or the phone gets hot, the phone stops filling holes itself and
  leaves it to the PC: the phone only measures, tracks and sends; the PC returns only the cells ARCore did
  not measure.
- **Clean training data.** Points the PC only *estimated* are shown on the phone but are kept out of the
  training package; training starts from measured and triangulated points only.
- **Full HD straight to the PC.** Keyframe photos at full resolution go directly to the PC during the
  scan (the phone keeps a half-size copy); when the scan's package arrives, the PC swaps the full-size
  photos in and rescales the camera intrinsics, so training sees the full detail without filling the phone.

## 5. Training and the scan film (VLPS Trainer)

The PC trains the scan into high-quality Gaussian splats on the graphics card (gsplat), starting from the
phone's points and keyframes. During the scan the phone writes a **points journal**: every batch of points
with its time, the camera position and *which source made it* (main measured, main AI fill, ultrawide,
tele, PC fine depth, PC triangulation). From it the Trainer makes **FILM SCAN**: a vertical film where,
above, an axonometric map shows the points flying from the camera that made them and landing, then
turning into splats, and below, the frame photos interpolated by optical flow, with sound.

## 6. The scan as an instrument (Play)

After scanning, the scan becomes millions of particles with physics, driven by touch (up to 3 million,
with cell culling and level of detail). Touching a point plays a note from its colour, from its place in
space (spatial sound); every visual style has its own synthesiser; beats and an arpeggiator follow the
same key; colours can take nuances from the chosen instrument's palette.

## 7. One build for every phone

The AI runs through one runtime that picks the phone's NPU (Snapdragon, MediaTek, Google Tensor…), else
its GPU, else its CPU. The scan adapts its pace and the cameras it uses to what the phone can do.

---

### Timeline (2026)

| Date | Milestone |
|---|---|
| early December | VLPS (then "Splatter"): live Gaussian splat scanning in AR on a phone, Play mode |
| 14 December | "Take a walk": scanning while walking; main + ultrawide running beside ARCore confirmed on device |
| 14–15 December | Tele 3× added: all three back cameras at once during a scan |
| 16–18 December | Tele far depth: AI seeds, tele–tele triangulation along the route, ground by sectors |
| 18 December | One adaptive build for any phone (NPU / GPU / CPU) |
| 19–21 December | PC FUSION: live phone–PC scanning, Full HD keyframes to the PC, FILM SCAN |
| 21 December | Version 452 with PC FUSION prepared for Google Play closed testing; this disclosure published |
| 26 December | Version 1.2 public on Google Play |

### Diagrams

![The three cameras](docs/cameras.svg)
![Live fusion](docs/fusion.svg)
![Tele triangulation along the route](docs/triangulation.svg)

---

© 2026 Valeriu Petrut Viasu (vloop). All rights reserved. This text and its diagrams are published as a
public description of the work and its date; no licence to the software is granted.
Named third-party components (ARCore, Depth Anything V2, Prompt Depth Anything, gsplat, LiteRT) belong to
their authors and are used under their own licences.
