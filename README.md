# HTDemucs three-stem, Core ML and ONNX

A research conversion of HTDemucs that returns three stems, drums, bass and other. It runs on an
iPhone through Core ML and on an Android phone through ONNX Runtime.

This is not an official Demucs or Meta release. Read [the terms](#terms) before you download: the
files are for non-commercial research and evaluation only.

| | iPhone | Android |
| --- | --- | --- |
| Release | [`htdemucs-three-stem-v60-coreml-v1`](https://github.com/matthewbae/htdemucs-three-stem-coreml/releases/tag/htdemucs-three-stem-v60-coreml-v1) | [`htdemucs-three-stem-v60-onnx-v1`](https://github.com/matthewbae/htdemucs-three-stem-coreml/releases/tag/htdemucs-three-stem-v60-onnx-v1) |
| Files | Five, which together are one compiled Core ML package | One ONNX file |
| Bytes | 147,749,138 in total | 90,227,623 |
| Needs | iOS 18 or later | ONNX Runtime 1.24.3, a 64-bit device |

Both are the same network with the same weights. The terms are the
[research and evaluation notice](LICENSE.md). These are research weights, not cleared for commercial
use.

## File for Android (ONNX)

| Release file | Bytes | SHA-256 |
| --- | ---: | --- |
| `stem-deck-three-stem-v60-core-fp16.onnx` | 90,227,623 | `a021d59eea1bb33f81994c0239d9dc7ec5babc5ef9d79f6d7c6435df1aa91846` |

To check a download:

```sh
shasum -a 256 -c SHA256SUMS.onnx
```

## Files for iPhone (Core ML)

| Release file | Place in the package | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `htdemucs-v60-coreml.analytics.coremldata.bin` | `analytics/coremldata.bin` | 243 | `021e932244f76536720a24560b60f57951f333d372fcec6f0a9aa6c9fb96bfc4` |
| `htdemucs-v60-coreml.coremldata.bin` | `coremldata.bin` | 353 | `72aac6c1952d6812991fc9194c43a46f71a006b2e0e312567e80f3a22ac2f4a8` |
| `htdemucs-v60-coreml.metadata.json` | `metadata.json` | 7,598 | `88266648e61835b9ba81b441ef6db40c478da552b6b5fb755be7267012321ff5` |
| `htdemucs-v60-coreml.model.mil` | `model.mil` | 1,308,752 | `eb98c647e522bda311c7b57ad1b3f7594c304aec534c856e87862e74a88e1b2d` |
| `htdemucs-v60-coreml.weights.weight.bin` | `weights/weight.bin` | 146,432,192 | `420666f271b175d52c0c005b8e8068145b2837bba9cc4c50306be77c9a34aae3` |

The package is `StemSeparatorCore.mlmodelc`. A release cannot hold folders, so each file of the
package is attached under a flat name. A published file is never replaced. A changed model gets a
new file name.

To check a download:

```sh
shasum -a 256 -c SHA256SUMS
```

## Using it in Stem Deck

Stem Deck is a practice app for musicians that splits a recording into stems on the phone. It ships
without a model. Its Models screen lists this one as HTDemucs and, when you choose it, downloads the
files for your phone from this repository's releases and checks each against the sizes and SHA-256
values above: the five Core ML files on an iPhone, the one ONNX file on Android.

On an iPhone you can also install it by hand:

1. On the iPhone, download all five release files and save them to Files.
2. In Stem Deck, open Models and tap "Import from Files" on the HTDemucs card.
3. Select all five files together and confirm.

Either way, Stem Deck matches each file by its size and SHA-256, so the file names do not matter,
and it installs the model only if all five match. The model needs an iPhone 14 or newer with at
least 5 GB of memory.

## What it does

The network takes 7.8 seconds of 44.1 kHz stereo audio (343,980 frames) and returns three stems:
drums, bass and other. Other is everything that is not drums or bass, vocals included.

The package holds two functions that share one set of weights. `fast` mixes 16-bit and 32-bit
arithmetic. `safe` computes in 32-bit and is the fallback when `fast` returns a value that is not
finite. Both take the audio and a spectrogram of it, and both return a waveform part and a
spectrogram part.

The ONNX file is the same network with one entry point. Its weights are stored in 16-bit and
widened to 32-bit for arithmetic, and it takes and returns the same four tensors. Stem Deck runs it
with ONNX Runtime 1.24.3 on the processor.

The forward and inverse Fourier transforms are in neither the package nor the ONNX file. The app
that runs the model computes the input spectrogram, turns the spectrogram output back into audio and
adds the two parts. Without that code the model does not produce stems.

## Where it comes from

1. **HTDemucs, official weights.** The starting point is the `htdemucs` checkpoint (`955717e8`) from the
   [Demucs project](https://github.com/facebookresearch/demucs), described in "Hybrid Transformers
   for Music Source Separation". Its README says the checkpoint was trained on MUSDB-HQ and 800
   more songs.
2. **Three outputs.** The four output heads (drums, bass, other, vocals) were merged into three by
   adding the vocals head into the other head. The merge is exact: the three-stem network returns
   what the four-stem network returns with vocals and other summed.
3. **A short adaptation.** The four final projection tensors, 6,930 of 41,982,146 parameters, were
   trained for 100 steps with a loss that also held the network close to its starting behaviour. The
   steps used Slakh2100, AlbumDB, HHDS and the developer's own productions. Every other parameter is
   unchanged from the official weights.
4. **Conversion.** The result was converted to Core ML and to ONNX with 16-bit stored weights, and the Fourier
   transforms were moved out of the graph.

On the developer's fixed development screens the three-stem network scores no more than 0.1 dB
below the official weights on drums and on bass. That is a claim of parity with the official
weights on those screens and nothing more.

Research reference: Simon Rouard, Francisco Massa and Alexandre Défossez, "Hybrid Transformers for
Music Source Separation", ICASSP 2023.

## Limits

- Almost all of the weights are the official HTDemucs weights, so the limits on those weights apply
  here. See the terms below.
- It has no separate vocal stem.
- Separation is an estimate. Expect some bleed between stems, and artefacts on dense passages.
- Memory use is high. Stem Deck does not run it on phones with less than 5 GB of memory. On
  Android the process has used about 2.3 GB at its peak in an emulator.

## Terms

The full text is in [LICENSE.md](LICENSE.md). In short:

- You may download the files from this repository and run them for personal, non-commercial research
  and evaluation.
- Commercial use, redistribution, and using the files to build another model need written
  permission.
- The author of the official HTDemucs weights has written: "The model weights are not covered by
  the MIT license, and are provided only for scientific purposes."
  ([source](https://github.com/facebookresearch/demucs/issues/327#issuecomment-1134828611)). Nothing
  here widens that statement or grants anything on behalf of the upstream owners.

Credits and third-party notices are in [NOTICES.md](NOTICES.md).

If you hold rights in the upstream weights and want these files taken down, open an issue in this
repository.

The files are experimental and provided as is, without warranty of any kind. This page is a rights
record, not legal advice.
