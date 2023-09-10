The toolbox provides several options for plotting 1D NMR spectra. See more general plotting stuff [here](https://github.com/edisonomics/metabolomics_toolbox/wiki/General-Plotting)

**Basic types plots:**

A simple plot of NMR spectra stacked:
    [display1D](https://github.com/edisonomics/metabolomics_toolbox/wiki/display1D)

The most common way to plot is to use Matlab's plotr function, which reverses the x-axis (common for NMR spectra):
    [plotr](https://github.com/edisonomics/metabolomics_toolbox/blob/master/metabolomics_toolbox/code/base_functions/plotr.m)

For plotting groups of spectra together by color:
    [plot_spec](https://github.com/edisonomics/metabolomics_toolbox/wiki/plot_spec)

To put several plots together in the same figure:
    [MultiplePlot](https://github.com/edisonomics/metabolomics_toolbox/wiki/MultiplePlot)

For plotting the loadings (contributions of features towards the separation):
[VisLoadings1D](https://github.com/edisonomics/metabolomics_toolbox/wiki/VisLoadings1D)


**Modifications of Spectral (plotr-style) Plots:**

highlight region(s) of interest: [highlightROIs](https://github.com/edisonomics/metabolomics_toolbox/wiki/highlightROIs)
