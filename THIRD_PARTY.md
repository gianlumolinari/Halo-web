# Third-party software in this page

| Software | Licence | Source |
|---|---|---|
| Pyodide 314.0.8 (`pyodide/`, `libraries.bin`) | MPL 2.0 | <https://github.com/pyodide/pyodide> |
| CPython standard library (`libraries.bin`) | PSF Licence | <https://github.com/python/cpython> |
| Python packages (`libraries.bin`, `pyodide/*/*.whl`) | The licence of each package is inside its file, in the folder `*.dist-info` | <https://pypi.org> |
| SpiceyPy 8.5.0 with the CSPICE toolkit of NAIF, compiled for Pyodide | MIT; CSPICE under the [rules of NAIF](https://naif.jpl.nasa.gov/naif/rules.html) | <https://github.com/AndrewAnnex/SpiceyPy>, <https://naif.jpl.nasa.gov> |
| fzstd 0.1.1 (in `main.js`, `worker.js`) | MIT, text below | <https://github.com/101arrowz/fzstd> |
| KaTeX 0.19.8 (in `main.js`, `main.css`, `fonts/`) | MIT, text below | <https://github.com/KaTeX/KaTeX> |

NumPy, SciPy and SpiceyPy are repackaged without their tests, and some parts of SciPy are in `later/scipy_rest.zip`; the files themselves are not changed.

The ephemeris DE440s, the leap seconds and the planetary constants are kernels of NAIF (NASA/JPL). DE440s is cut into parts by date with SPICE's own routine; its records are not changed.

The positions of the moons of Jupiter, Saturn, Neptune and Pluto from 2026 to 2035 are state vectors of the JPL Horizons system (ssd.jpl.nasa.gov), stored as SPK files.

## KaTeX

```
The MIT License (MIT)

Copyright (c) 2013-2020 Khan Academy and other contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## fzstd

```
MIT License

Copyright (c) 2020 Arjun Barrett

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.```
