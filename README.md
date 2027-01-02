# Halo in the browser

**[Open Halo](https://gianlumolinari.github.io/Halo-web/)** – astrodynamics and mission design in a web page, without an installation.

This repository holds the finished web page of [Halo](https://github.com/gianlumolinari/Halo), a desktop application and
Python/Fortran library for spacecraft trajectory design in multi-body models. The source code, the documentation, the library guide
and the installers of the desktop version are in the [main repository](https://github.com/gianlumolinari/Halo).

The Python code of Halo runs in the browser with [Pyodide](https://pyodide.org). The Fortran propagators are compiled to
WebAssembly. All computations run on the computer of the visitor; sessions and settings stay in the browser.

## Requirements

- A recent browser with WebGL 2 and WebAssembly exception handling, and a window at least 1000 pixels wide.
- The first visit loads about 17 MB before the window opens, and further data in the background. Later visits start from the files kept
  in the browser.

## Differences from the desktop version

- Look-ups of new objects at JPL Horizons and in the JPL Small-Body Database are not available, because these services do not accept
  requests from web pages. The bodies, orbits and trajectories contained in Halo are available.
- ESA's detailed spacecraft models may not be redistributed. NASA's models, or models built after official pictures, are shown instead.
- Animations are saved as GIF, not as MP4.
- Where a browser does not allow shared memory, as in some private windows, computations use one processor core and take longer.

## Licence

Halo is released under the [BSD 3-Clause Licence](LICENSE). The software included in this page is listed in
[THIRD_PARTY.md](THIRD_PARTY.md). Textures, shape models and spacecraft models keep the licences of their sources:
[textures](halo/data/textures/ATTRIBUTION.md), [shapes](halo/data/shapes/ATTRIBUTION.md), [models](halo/data/models/ATTRIBUTION.md).
