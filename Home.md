Welcome to the flow-extension-proteolysis wiki!

This is a guide for using the code we have created for multiplexed single molecule experiments. This wiki will show you how to sort tethered bead trajectories based on their mobilities. This is designed for a tethered particle motion based implementation of flow-extension. In particular this code will allow you to analyze both the inherent tethered particle motion of your beads as well as kinetics of enzyme-dependent, or pure force-dependent, release of those beads. These scripts were written to analyze data where the tethered particles extend in the negative x-direction.

Requirements: MATLAB (with 'Statistics' and 'Curve Fitting' toolboxes)

Other useful software: FIJI (For manual inspection of movies and images)

1.   The first thing you need to do to implement this code is to acquire a time-lapse dataset of particles and to use your favorite particle tracking software to create a set of trajectories, or tracks. 
     We provide a script (see complete_trackingOME_script.m and renameFOVBF.m) that implements particle tracking code written by Maria Kilfoil and colleagues (Pelletier, V. et al. (2009) Phys Rev Lett 102, 188303) for MATLAB, based on algorithms written by John Crocker and David Grier in the IDL language (Crocker, J.C. and Grier, D.G. (1996) J Coll Interface Sci 179, 298-310). 
     I have (or will soon) include sample datasets that are of a small file size for ease of implementing tracking yourself.

2.   Once you have your tracks, the scripts in this package will measure flow-extension displacements (track_analyzer_script_v7.m) for time intervals as you specify and sort into bins based on distance intervals you specify. Typically, the first 200 seconds are the phase for the "initial position" and once flow is on the phase for "extended position" can be measured in about 25 seconds. Many parameters are calculated (described in the comments) and we use Gaussian fitting to calculate position of beads.**
     For many of you, this level of analysis might be sufficient for characterizing your data, however if you wish to perform subsequent kinetic analysis of the sorted trajectories, proceed to 'step 3'

3.   Your sorted trajectories can then be used to do you science! We have written code to analyze kinetic curves for performing enzymology with hydrolytic enzymes (like endonuclease or proteases) using so-called "bead loss assays." This script (particlecounuer_complete_ver.m) individually analyzes the previously identified sub-populations of beads and calculates the fraction of beads remaining over time (akin to a survival curve).^^

4. Once the bead loss curves have been defined, the rates of hydrolysis (that is, rate of proteolysis) can be calculated in MATLAB by fitting to either a single or double exponential (particlecounter_likeaglove.m).++

Footnotes

**   = a close approximation can be determined from averaging position data in the intervals above (which would not require the 'statistics' toolbox).

^^  = Additionally, we have implemented a procedure to identify the start of bead loss in an unbiased manner (track_analysis_startloss.m, which cannot be applied to curves such as negative controls).

++ = Alternatively, the data can be saved as a .csv file and fitting can be done with software of your choice (which would not require the 'curve fitting' toolbox) 