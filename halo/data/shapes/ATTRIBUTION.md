# Minor-Body 3D Shape Model Attribution

The files in this folder are not covered by the licence of Halo; they keep the terms of their sources, listed below.

All 3D shape models in this directory are derived from public-domain or
open scientific spacecraft/radar archives (centered, unit-normalized with
original ``scale_km`` stored, and compactly resampled to ~3,000–6,000 triangles
for real-time offline rendering and polyhedron-gravity prototyping):

- **`67p.npz`, `lutetia.npz`, `steins.npz`, `deimos.npz`** — ESA Rosetta / NAIF
  SPICE DSK archive (`naif.jpl.nasa.gov/pub/naif/ROSETTA/kernels/dsk/`).
- **`phobos.npz`** — NASA/JPL NAIF generic satellite DSK (`phobos_3_3.bds`).
- **`bennu.npz`** — NASA OSIRIS-REx PDS4 SPICE DSK archive
  (`bennu_g_12600mm_alt_obj_0000n00000_v021a.bds`, OLA global shape model).
- **`ryugu.npz`** — JAXA Hayabusa2 DARTS archive (`SHAPE_SFM_49k_v20180804.obj`,
  Watanabe et al. 2019, *Science*).
- **`didymos.npz`, `dimorphos.npz`** — NASA DART PDS4 SPICE DSK archive
  (`didymos_g_09309mm_spc`, `dimorphos_g_00972mm_spc`).
- **`itokawa.npz`** — JAXA Hayabusa / NASA NAIF generic asteroid DSK
  (`hay_a_amica_5_itokawashape_v1_0_64q.bds`, AMICA global shape model).
- **`eros.npz`** — NASA NEAR Shoemaker / NASA NAIF generic asteroid DSK
  (`near-a-msi-5-erosshape-v1_0_64q.bds`, MSI global shape model).
- **`vesta.npz`** — NASA Dawn / NAIF DSK (`dawn_vesta_grv_icq0128_v1.bds`,
  Framing Camera + gravity-constrained global model).
- **`psyche.npz`** — NASA Psyche / NAIF DSK (`psyche_shepard2021_k003_v1.bds`,
  Shepard et al. 2021).
- **`kleopatra.npz`, `toutatis.npz`, `geographos.npz`, `golevka.npz`,
  `mithra.npz`, `castalia.npz`** — NASA/JPL Asteroid Radar Research shape
  models (`echo.jpl.nasa.gov/asteroids/shapes/`).
