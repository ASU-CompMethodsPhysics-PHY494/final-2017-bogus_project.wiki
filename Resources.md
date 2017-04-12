## Resources
### External Research, Algorithms, and Documentation

For equations use [mathURL](mathurl.com) and paste the link (with a .png suffix) as an image. Only way GitHub will do equations nicely. 

_Computational Physics_, Chapter 22 contains all of the algorithms used thus far. First, the initial position, momentum, and shape of a 2D wavepacket is given by:

![initial localization](http://mathurl.com/mgjmlrg.png)

The above equation can be used to set our wavepacket initial conditions across the 3D lattice we're going to simulate the wavepacket in. It should be noted that the book is using atomic units for convenience, as should we. H_bar = 1 in this basis, for example. Our initial 2D box should be about 5.2 Angstroms length on each side for easy comparison.

To update the wavepacket's unusual waveform, we'll need to 'leapfrog' between updating the Real and Imaginary parts. Both parts can be separately used to calculate the probability later, so we should be good with either.

