# Credits and third-party notices

## HTDemucs weights

The weights start from the official `htdemucs` checkpoint of the Demucs project,
<https://github.com/facebookresearch/demucs>. The project's source code is under the MIT licence
below. Its author has said the model weights are not covered by that licence and are provided only
for scientific purposes; see [LICENSE.md](LICENSE.md).

Simon Rouard, Francisco Massa and Alexandre Défossez, "Hybrid Transformers for Music Source
Separation", ICASSP 2023.

## Demucs source code

The network's architecture comes from the Demucs source code.

```text
MIT License

Copyright (c) Meta Platforms, Inc. and affiliates.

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

## Core ML conversion approach

The conversion's real-valued Fourier transforms and its decomposed attention follow
[`dexxdean/htdemucs-coreml`](https://github.com/dexxdean/htdemucs-coreml) at commit
`d6fe735f2c485f88cce9db123f4bacc3a9d3f02a`.

```text
MIT License

Copyright (c) 2026 Dejan Nikolic

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute,
sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT
OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## Data used in the short adaptation

The 100 adaptation steps used these datasets, each offered under the Creative Commons Attribution
4.0 International licence, and the developer's own productions:

- Slakh2100, by Ethan Manilow, Gordon Wichern, Prem Seetharaman and Jonathan Le Roux.
- AlbumDB, Zenodo record 19683001.
- HHDS, Zenodo record 823037.

See each dataset's own page for its full citation.
