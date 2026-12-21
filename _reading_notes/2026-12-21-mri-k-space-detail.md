---
layout: reading-note
title: "Why an MRI Image Can Keep Its Pixel Count but Lose Fine Detail"
date: 2026-12-21
summary: "An original learning companion on MRI spatial encoding, k-space coverage, and the difference between reconstructed matrix size and retained spatial detail."
source_book: "Medical Imaging Systems: An Introductory Guide"
source_url: "https://www.ncbi.nlm.nih.gov/books/NBK546152/"
source_citation: "Lugauer, F., & Wetzl, J. (2018). Magnetic Resonance Imaging, Chapter 6, Sections 6.2.2 and 6.2.3. In A. Maier, S. Steidl, V. Christlein, & J. Hornegger (Eds.), Medical Imaging Systems: An Introductory Guide (pp. 91–118). Springer. https://doi.org/10.1007/978-3-319-96520-8_6"
keywords: [MRI, k-space, Fourier transform, spatial resolution, reconstruction, imaging AI, quality assurance]
---

## A matrix is not a measurement of detail

Two reconstructed MRI images may both contain 256 by 256 pixels, yet one may represent small structures less faithfully than the other. Counting pixels tells us how many output samples were stored, not which spatial variations were measured or retained during reconstruction.

Felix Lugauer and Jens Wetzl introduce the relationship between spatial encoding and Fourier representation in Chapter 6 of *Medical Imaging Systems: An Introductory Guide*. This companion extends that foundation into an original experiment about information loss and quality assurance. The aim is to distinguish the dimensions of an image array from its actual ability to represent fine structures.

## Think in spatial frequencies

A spatial frequency describes how rapidly an image pattern changes over distance. Broad, gradual intensity variations correspond to lower frequencies; rapidly alternating patterns and sharp transitions require higher frequencies.

MRI uses magnetic field gradients to encode spatial information in measured signals. Under a simplified Fourier imaging model, the resulting measurements occupy a frequency-domain representation called k-space. Reconstruction converts these data into spatial image values. A k-space sample is not simply the brightness of a corresponding anatomical pixel.

Consider a reconstruction that retains the central part of k-space but replaces the outer samples with zeros. An inverse transform can still generate an array with the original dimensions. Nevertheless, rapid spatial variations are suppressed because the associated frequency components have been removed.

The exact appearance depends on the sampling pattern and reconstruction method. Abrupt truncation may also produce oscillations near boundaries, rather than only smooth blur. This is different from periodically skipping frequency samples across the original extent, which can create aliasing in a conventional reconstruction.

## A practical exercise: eight pixels, different information

Use Python, a spreadsheet, or a calculator to construct a synthetic one-dimensional signal. For integer positions n from 0 through 7, define:

`x[n] = 100 + 20*cos(2*pi*n/8) + 10*cos(6*pi*n/8)`

The first term is a constant background. The second completes one cycle over the eight samples. The third completes three cycles and represents a finer pattern. These are arbitrary intensity units, not actual MRI measurements.

Create a second signal by removing only the three-cycle component:

`y[n] = 100 + 20*cos(2*pi*n/8)`

Compare selected positions:

| Position n | Original x | Reduced-detail y |
|---:|---:|---:|
| 0 | 130 | 120 |
| 2 | 100 | 100 |
| 4 | 70 | 80 |
| 6 | 100 | 100 |

Both arrays contain eight samples. Their average value is 100. Yet the reduced-detail array lacks an entire frequency component, and individual intensities differ.

To reproduce this using NumPy, calculate the discrete Fourier transform, remove the conjugate pair representing three cycles, and reconstruct on the same eight-point grid:

```python
import numpy as np

n = np.arange(8)
x = 100 + 20*np.cos(2*np.pi*n/8) + 10*np.cos(6*np.pi*n/8)
spectrum = np.fft.fft(x)
spectrum[[3, 5]] = 0
y = np.fft.ifft(spectrum).real
expected = 100 + 20*np.cos(2*np.pi*n/8)
assert np.allclose(y, expected)
assert np.isclose(np.mean((x - y)**2), 50)
```

The root mean squared difference is approximately 7.07 intensity units. This experiment isolates one frequency component; it is not a simulation of a complete scanner, a recommended acquisition protocol, or a clinical image-quality threshold.

## Why this matters for quality and imaging AI

A larger output matrix does not guarantee that small features become more distinguishable. Interpolation can populate a denser grid, but it cannot independently supply missing measurements. A reconstruction algorithm may estimate missing information using additional measurements or assumptions; such estimates still need task-specific validation.

For a quality-improvement project, document the acquisition matrix, reconstructed matrix, field of view, reconstruction settings, and any applicable acceleration or filtering parameters. Use a suitable phantom to compare measurable spatial detail under controlled conditions. Where a reconstruction method changes, compare task-relevant features against an appropriate reference rather than judging improvement by pixel count or smoothness alone.

For machine learning, record the provenance of reconstructed images as well as the final input dimensions. Two pipelines that both resize images to 224 by 224 pixels can preserve different amounts of useful information. If a classifier relies on small features, evaluate its performance across the relevant reconstruction conditions using independent data.

Explore the imaging work in the [DataForSolution project portfolio](/projects/). As an independent software exercise, extend the eight-sample example to a two-dimensional synthetic pattern and compare reconstruction errors after removing selected spatial frequencies. Keep this educational experiment separate from claims about the diagnostic performance of any existing project.

## Read the source

Read the authorized [Magnetic Resonance Imaging chapter at NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK546152/) or its [Springer chapter record](https://link.springer.com/chapter/10.1007/978-3-319-96520-8_6). The cataloged book is open_access under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This independent companion contains original explanations, code, and synthetic values, not reproduced source figures or extended passages.

## Reflection question

**If two MRI datasets have the same reconstructed matrix size, what evidence would you require before concluding that they preserve equivalent spatial detail for an AI task?**
