Importing Data to Matlab from machine files.

For data processed in TopSpin: 
[Load1D](https://github.com/edisonomics/metabolomics_toolbox/wiki/Load1D)

For data processed in NMRPipe:
[loadallft](https://github.com/edisonomics/metabolomics_toolbox/wiki/loadallft)
[pipe2matlab](https://github.com/edisonomics/metabolomics_toolbox/wiki/pipe2matlab)

For data from MNova:
[mnova2matlab](https://github.com/edisonomics/metabolomics_toolbox/blob/20a7917e644965b780098b3a12455f6df877d28a/metabolomics_toolbox/code/mnova2matlab.m) or [importMNova](https://github.com/edisonomics/metabolomics_toolbox/blob/c526ecf466d1d111b1240947a88dcd3ab9a71f1e/metabolomics_toolbox/code/importMNova.m)

loadStudyFTdata

After that, we convert the 'spectra' structure to matrices:
[Setup1D](https://github.com/edisonomics/metabolomics_toolbox/wiki/Setup1D)


For 2D spectra, the corresponding functions are:
For data processed in TopSpin: 
[Load2D](https://github.com/edisonomics/metabolomics_toolbox/wiki/Load2D)


Now the data are in a format that most functions can work with.


Next Steps: see [1D-Processing](https://github.com/edisonomics/metabolomics_toolbox/wiki/1D-Processing) or [2D-Processing](https://github.com/edisonomics/metabolomics_toolbox/wiki/2D-Processing)
