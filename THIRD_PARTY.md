# Third-party software in this page

| Software | Licence | Source |
|---|---|---|
| Pyodide 314.0.8 (`pyodide/`) | MPL 2.0 | <https://github.com/pyodide/pyodide> |
| CPython standard library, in Pyodide | PSF Licence | <https://github.com/python/cpython> |
| Python packages (`pyodide/*/*.whl`) | The licence of each package is inside its file, in the folder `*.dist-info` | <https://pypi.org> |
| SpiceyPy 8.5.0 with the CSPICE toolkit of NAIF, compiled for Pyodide | MIT; CSPICE under the [rules of NAIF](https://naif.jpl.nasa.gov/naif/rules.html) | <https://github.com/AndrewAnnex/SpiceyPy>, <https://naif.jpl.nasa.gov> |
| KaTeX 0.19.8 (in `main.js`, `main.css`, `fonts/`) | MIT, text below | <https://github.com/KaTeX/KaTeX> |

The ephemeris DE440s, the leap seconds and the planetary constants in `eph/` are kernels of NAIF (NASA/JPL).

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
