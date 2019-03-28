Welcome to the flow-extension-proteolysis wiki!

This is a guide for using the code we have created for multiplexed single molecule experiments. This wiki will show you how to sort tethered bead trajectories based on their mobilities. This is designed for a tethered particle motion based implementation of flow-extension. In particular this code will allow you to analyze both the inherent tethered particle motion of your beads as well as kinetics of enzyme-dependent, or pure force-dependent, release of those beads. These scripts were written to analyze data where the tethered particles are Data should be a acquired such

Requirements: MATLAB
Other useful software: FIJI

1. The first thing you need to do to implement this code is to acquire a time-lapse dataset of particles and to use your favorite particle tracking software to create a set of trajectories, or tracks. We implement particle tracking software written by Maria Kilfoil and colleagues (Ref) for MATLAB, based on algorithms written by John Crocker and David Grier in the IDL language (ref). I have included a sample dataset that has a small file size for ease of implementing code.

2. Once you have your tracks, the scripts in this package will measure flow-extension displacements and calculate the rate of bead loss for various sub-populations of beads

...
ToDo
...