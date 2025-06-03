---
### How to use metabolomics-toolbox:
We recommend using [NMRbox](https://nmrbox.nmrhub.org/software/metabolomics_toolbox?filter=all~metabolomics#Software%20versions).
To set up the environment, refer to the instructions for [NMRbox account](https://www.protocols.io/private/636883BB498811EDA7700A58A9FEAC02), [NMRbox VM](https://www.protocols.io/private/ADF80C6A498C11EDA7700A58A9FEAC02), and [toolbox on NMRbox](https://www.protocols.io/private/8E105AA966EC11EFA4190A58A9FEAC02).

---

### Available base functions:
|Category|1D|2D|
|-|-|-|
|Loading data| `load1DTopspin` `load1DPipe` `mnova2matlab` `importMNova`|  `Load2D` `pipe2matlab`|
|Formatting data|`Setup1D`|`Setup2D`|
|Referencing| `reference1D` | `ref_spectra2D` |
|Reference deconvolution|`referenceDeconvoluteFT1`*|
|Region removal|`remove_region`||
|Alignment|`guide_align1D`|`HATS` `star_align2D`|
|Binning|`opt_bucket`|`segment2D` `bin2D`|
|Normalization|`normcheck` `normalizeSamples`*|`normcheck` `normalizeSamples`|
|Scaling|`varcheck` `scaleFeatures`*|`varcheck` `scaleFeatures`|
|Group separation|`nipalsPCA` `VisScores` `plsCV` `visLoadPeaklist`|`nipalsPCA` `VisScores`  |
|Feature extraction|`STOCSY` `multiSTOCSY`|
|Compound annotation|`makeDatabaseInput`*|
|General plotting|`plotr` `displaypeak1D` `displaySpectra3D`|`vis2D`  `stackplot` 

---
*: Available in Version 2 or later

Note: This wiki project was originally led by Michael T. Judge. The legacy wiki is archived in [here](https://github.com/artedison/Edison_Lab_Shared_Metabolomics_UGA/wiki).
