# 3D CAD Model Attribution

The files in this folder are not covered by the licence of Halo; they keep the terms of their sources, listed below.

All `.npz` 3D triangle meshes and embedded flight textures in this directory are derived from public-domain CAD models published by NASA in **NASA 3D Resources**:

- Repository: https://github.com/nasa/NASA-3D-Resources
- License: NASA Public Domain (US Government Work)

## Bundled Models
- `jwst.npz` — James Webb Space Telescope (B) (36-material CAD)
- `hubble.npz` — Hubble Space Telescope (A) (UV-textured flight model)
- `roman.npz` — Nancy Grace Roman Space Telescope (A) (36-material CAD)
- `voyager.npz` — Voyager Probe (B) (UV-textured flight model)
- `rosetta.npz` — Rosetta (UV-textured flight model)
- `cassini.npz` — Cassini-Huygens (A) (UV-textured flight model)
- `parker.npz` — Parker Solar Probe (UV-textured flight model)
- `iss.npz` — International Space Station (B) (19-material CAD)
- `juno.npz` — Juno (A) (UV-textured flight model)
- `osiris.npz` — OSIRIS-REx (41-material CAD)
- `lro.npz` — Lunar Reconnaissance Orbiter (B) (UV-textured flight model)
- `tess.npz` — Transiting Exoplanet Survey Satellite (B) (UV-textured flight model)
- `mro.npz` — Mars Reconnaissance Orbiter (A) (UV-textured flight model)
- `cubesat_1u.npz` — CubeSat 1 RU Generic (18-material CAD)
- `cubesat_3u.npz` — CubeSat MiRaTa 3U (19-material CAD)
- `shuttle.npz` — Space Shuttle (A) (colorized flight stack)
- `saturn_v.npz` — Saturn V
- `launch_pad.npz` — Mobile Launcher / Launch Pad
- `dawn.npz`, `deep_impact.npz`, `galileo.npz`, `messenger.npz`, `near.npz`, `pioneer10.npz`,
  `stardust.npz`, `ulysses.npz` — the spacecraft of the same names
- `new_horizons.npz` — New Horizons, from the 3D model of NASA/JHUAPL on science.nasa.gov
- `europa_clipper.npz` — Europa Clipper, NASA/JPL-Caltech, from https://science.nasa.gov/resource/europa-clipper-3d-model/ (not in the
  repository above)
- `artemis_themis.npz` — NASA 3D Resources: THEMIS / ARTEMIS spacecraft (public domain, NASA/UC Berkeley)

## NASA's Eyes on the Solar System

`artemis2.npz`, `capstone.npz`, `cubesat_6u.npz` (MarCO), `dart.npz`, `euclid.npz`, `hayabusa2.npz`, `juice.npz`, `lucy.npz`, `mars_express.npz`,
`psyche.npz`, `soho.npz`: the models of NASA/JPL-Caltech at https://eyes.nasa.gov/apps/solar-system, converted by `tools/glb_to_npz.py`. NASA's
guidelines for its images and media allow the use of its 3D models for education, information, computer simulations and web pages, with NASA named
as the source and without implying an endorsement: https://www.nasa.gov/nasa-brand-center/images-and-media/

## Built for Halo

BepiColombo, EQUULEUS, Gaia, Genesis, Hayabusa, Hera, Hiten and MMX are built by `tools/make_spacecraft.py` from the published dimensions and after
official pictures; the file names them. No official model of these eight was found that may be passed on. The rockets are drawn in
`gui/rockets.py`, to the published heights and diameters.

## Not included: models of the European Space Agency

ESA offers detailed models of ten of its spacecraft at https://scifleet.esa.int and does not allow others to pass them on
(https://www.esa.int/Services/Terms_and_conditions). `halo models fetch`, or the button on the page Missions, downloads them
from ESA to the user's own folder.

# Mission trajectories

`src/halo/data/kernels/*.npz` are states sampled from the SPICE kernels of the missions: NAIF (NASA/JPL), JPL Horizons
and the ESA SPICE Service. The dates after which a path is a prediction are those that JPL Horizons
gives for each spacecraft. The kernels themselves are not included; `tools/build_mission_data.py` names the file each
trajectory comes from.
