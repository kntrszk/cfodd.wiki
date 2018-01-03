**Welcome to the CFODD wiki!**

# **Description**

CFODD (Contoured Frequency by Optical Depth Diagram) is a model diagnostic metric that evaluates warm rain formation microphysical processes against satellite observations. The methodology combines satellite cloud observables (e.g. radar reflectivity, cloud optical depth and cloud-top effective particle radius) to construct a particular statistics that "fingerprint" signatures of the warm rain formation process in the form of a contoured frequency diagram of radar reflectivity by in-cloud optical depth ([Suzuki et al. 2010](http://journals.ametsoc.org/doi/abs/10.1175/2010JAS3463.1); [Nakajima et al. 2010](http://journals.ametsoc.org/doi/abs/10.1175/2010JAS3276.1)). The statistics are typically classified according to different ranges of the cloud-top particle size to depict how vertical microphysical structures tend to transition from non-precipitating clouds to precipitating clouds as a fairly monotonic function of the cloud-top particle size. The corresponding statistics are constructed from output of a given model for comparisons with the satellite-based statistics to expose how the model realistically represents the warm rain formation process in a statistical sense. The methodology is applicable to both global climate models and cloud-resolving models. The multi-model analysis studies identified a common bias of "too frequent rain" among principal CMIP5 climate models ([Jing et al. 2017](http://onlinelibrary.wiley.com/doi/10.1002/2017JD027310/full); [Suzuki et al. 2015](http://journals.ametsoc.org/doi/abs/10.1175/JAS-D-14-0265.1)) as well as in cloud-resolving models (RAMS and NICAM; [Suzuki et al. 2011](http://journals.ametsoc.org/doi/abs/10.1175/JAS-D-10-05026.1)). The metric provides a key example for "process-oriented" model diagnostics that evaluates and constrains cloud microphysical processes. Such model constraint was also contrasted against traditional "performance-oriented" model evaluations to expose a dichotomy between them in a climate model ([Suzuki et al. 2013](http://onlinelibrary.wiley.com/doi/10.1002/grl.50874/abstract)), demonstrating the presence of error compensations at a fundamental process level in the model.

# **Sample results**

Shown below is a sample result that compares the statistics obtained with the methodology described above from joint CloudSat and MODIS satellite observations and GFDL CM3 model output. It is found that the model produces too much rain even when the cloud-top particle size (re) is small (5-10micron), in contrast to satellite-based statistics that depicts a dominance of non-precipitating profiles for re=5-10micron and transitions into precipitating profiles with increasing the particle size. This comparison exposes a fundamental model bias in representing the warm rain formation process. 

![](https://github.com/kntrszk/cfodd/blob/master/images/cfodd_sat_gfdl.png)
Fig: Sample statistics for the CFODD metrics obtained from A-Train satellite observations (upper) and GFDL-CM3 model output (lower). The statistics are classified according to the cloud-top particle size (left to right). The color contour represents occurrence frequency of the radar reflectivity (abscissa) normalized at each cloud optical depth (ordinate). 

# **Usage**

Fortran 90 codes for constructing the metric are available at the directory "code/fortran" in this repository. There are two codes: one for satellite-based statistics and the other for model-based statistics using GFDL-CM3 sample output. The satellite and model data required to run the codes are available upon request to Kentaroh Suzuki at ksuzuki@aori.u-tokyo.ac.jp. The data will be shared through Google Drive, to which the user will be given a permission to access. The sample results obtained from the code and data comparing the satellite-based and model-derived statistics are included in the directory "images".

# **References**

[Jing, X., K. Suzuki, H. Guo, D. Goto, T. Ogura, T. Koshiro, and J. Mulmenstadt, 2017](http://onlinelibrary.wiley.com/doi/10.1002/2017JD027310/full): A multi-model study on warm precipitation biases in global models compared to satellite observations. _J. Geophys. Res.: Atmos._, **122**, doi:10.1002/2017JD027310.

[Suzuki, K., G. Stephens, A. Bodas-Salcedo, M. Wang, J.-C. Golaz, T. Yokohata, and T. Koshiro, 2015](http://journals.ametsoc.org/doi/abs/10.1175/JAS-D-14-0265.1): Evaluation of the warm rain formation process in global models with satellite observations. _J. Atmos. Sci_., **72**, 3996-4014, doi:10.1175/JAS-D-14-0265.1.

[Suzuki, K., J.-C. Golaz, and G. L. Stephens, 2013](http://onlinelibrary.wiley.com/doi/10.1002/grl.50874/abstract): Evaluating cloud tuning in a climate model with satellite observations. _Geophys. Res. Lett._, **40**, 4464-4468, doi:10.1002/grl.50874.

[Suzuki, K., G. L. Stephens, S. C. van den Heever, and T. Y. Nakajima, 2011](http://journals.ametsoc.org/doi/abs/10.1175/JAS-D-10-05026.1): Diagnosis of the warm rain process in cloud-resolving models using joint CloudSat and MODIS observations. _J. Atmos. Sci._, **68**, 484-503.

[Suzuki, K., T. Y. Nakajima, and G. L. Stephens, 2010](http://journals.ametsoc.org/doi/abs/10.1175/2010JAS3463.1): Particle growth and drop collection efficiency of warm clouds as inferred from joint CloudSat and MODIS observations. _J. Atmos. Sci._, **67**, 3019-3032.

[Nakajima, T. Y., K. Suzuki, and G. L. Stephens, 2010](http://journals.ametsoc.org/doi/abs/10.1175/2010JAS3276.1): Droplet growth in warm water clouds observed by the A-Train. Part II: A multi-sensor view. _J. Atmos. Sci._, **67**, 1897-1907.
