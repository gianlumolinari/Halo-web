# Halo in the browser

**[Open Halo](https://gianlumolinari.github.io/Halo-web/)** · [Source code, documentation and desktop version](https://github.com/gianlumolinari/Halo)

## Summary

Halo is a desktop application and Python/Fortran library for spacecraft trajectory design in multi-body models. This repository
contains its browser version, which provides the pages of the desktop application without an installation. The dynamical models
include the two-body problem, the circular and elliptic restricted three-body problems [1], Hill's problem, the bicircular
problem, and an N-body model with planetary and lunar positions from the JPL ephemeris DE440 [2]. The equations and numerical methods are
documented in the [library guide](https://github.com/gianlumolinari/Halo/blob/main/docs/api/README.md).

## 1. Implementation

The Python modules of Halo are executed by CPython compiled to WebAssembly in the Pyodide distribution [3], together with NumPy and SciPy.
The Fortran propagators, which are based on the explicit Runge–Kutta method of order 8 of Dormand and Prince in the implementation of Hairer and
Wanner [4], are compiled to WebAssembly separately. Positions of the Sun, the planets and the Moon are evaluated with the SPICE Toolkit [5, 6] from
DE440s, the version of DE440 that covers the years 1849 to 2150. The three-dimensional views are drawn with WebGL 2.

All computations are performed on the computer of the user. Independent trajectories are distributed over the available processor
cores. Sessions and settings are stored in the browser and are not transmitted.

## 2. Agreement with reference data

The comparisons of the desktop version with published tables, JPL catalogue entries, and calculations with GMAT, GODOT and REBOUND have been
repeated with the WebAssembly build. All values agree with the references within the tolerances listed in the
[validation document](https://github.com/gianlumolinari/Halo/blob/main/docs/validation.md).

The browser and desktop versions do not give identical results to the last digit, because WebAssembly has no fused
multiply-add instruction and a different linear algebra library is used. The differences are of the order of the rounding error for regular
trajectories. They can grow along chaotic trajectories, in particular after close approaches.

## 3. Requirements

- A current browser with WebGL 2 and WebAssembly exception handling.
- A window at least 1000 pixels wide. The layout is not designed for phones.
- About 17 MB of data before the window opens at the first visit. Further data are loaded in the background, and later visits use the files
  kept in the browser.

## 4. Limitations

- **Force model.** Solar radiation pressure and the gravity field of the Moon are not available in the ephemeris correction.
- **Moons of the outer planets.** Ephemeris corrections in these systems are limited to the years 2026 to 2035.
- **Online catalogues.** New objects cannot be requested from JPL Horizons or the JPL Small-Body Database, which do not accept requests
  from other web pages. The bodies, orbits and trajectories distributed with Halo are available.
- **Spacecraft models.** ESA's detailed models may not be redistributed. Models by NASA, or models built from official pictures and published
  dimensions, are shown instead. LISA Pathfinder, SMART-1 and Solar Orbiter are shown without a model.
- **Parallel computation.** Where the browser does not permit shared memory, as in some private windows, one processor core is used.
- **Export.** Animations are saved as GIF, not as MP4.

Halo is intended for research, teaching and preliminary mission analysis. It is not operational flight software.

## References

1. V. Szebehely, *Theory of Orbits: The Restricted Problem of Three Bodies*, Academic Press (1967).
2. R. S. Park, W. M. Folkner, J. G. Williams and D. H. Boggs, *The JPL Planetary and Lunar Ephemerides DE440 and DE441*, The Astronomical
   Journal 161, 105 (2021). [doi:10.3847/1538-3881/abd414](https://doi.org/10.3847/1538-3881/abd414)
3. The Pyodide development team, *Pyodide*, Zenodo. [doi:10.5281/zenodo.5156931](https://doi.org/10.5281/zenodo.5156931)
4. E. Hairer, S. P. Nørsett and G. Wanner, *Solving Ordinary Differential Equations I: Nonstiff Problems*, 2nd ed., Springer (1993).
5. C. H. Acton, *Ancillary data services of NASA's Navigation and Ancillary Information Facility*, Planetary and Space Science 44,
   65–70 (1996). [doi:10.1016/0032-0633(95)00107-7](https://doi.org/10.1016/0032-0633(95)00107-7)
6. C. Acton, N. Bachman, B. Semenov and E. Wright, *A look towards the future in the handling of space science mission geometry*, Planetary and
   Space Science 150, 9–12 (2018). [doi:10.1016/j.pss.2017.02.013](https://doi.org/10.1016/j.pss.2017.02.013)

## Citation and licence

Please cite Halo with the data in [CITATION.cff](https://github.com/gianlumolinari/Halo/blob/main/CITATION.cff) of the main repository. Halo is
released under the [BSD 3-Clause Licence](LICENSE). The software included in this page is listed in [THIRD_PARTY.md](THIRD_PARTY.md).
Textures, shape models and spacecraft models keep the licences of their sources: [textures](halo/data/textures/ATTRIBUTION.md),
[shapes](halo/data/shapes/ATTRIBUTION.md), [models](halo/data/models/ATTRIBUTION.md).
