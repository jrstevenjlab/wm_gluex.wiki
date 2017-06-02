A complete description of all the information (ie. branches) available in the GlueX TTree format is provided on the [GlueX Wiki](https://halldweb.jlab.org/wiki/index.php/Analysis_TTreeFormat).

In order to access these quantities you need to use the "wrappers" which are provided in the DSelector code you're using for the analysis.  The DSelector provides access to these quantities through a library of functions which you can find in a separate [GitHub repository called gluex_root_analysis](https://github.com/JeffersonLab/gluex_root_analysis).  In that repository the library of functions can be found in directory libraries/DSelector/ where you can find functions that access different quantities.  

For example, if you want to calculate the "Kinematic Fit Confidence Level" you need to have access to the "ChiSq_KinFit" and "NDF_KinFit" variables in the TTree.  These are accessed by a function in [DParticleCombo.h](https://github.com/JeffersonLab/gluex_root_analysis/blob/master/libraries/DSelector/DParticleCombo.h) which you would access in your DSelector with the following line of code

`double locKinFitConfidenceLevel = dComboWrapper->Get_ConfidenceLevel_KinFit();`

Similar functions exist to obtain information from the other wrappers including the DNeutralParticleHypothesis and DChargedTrackHypothesis objects for the individual particles.