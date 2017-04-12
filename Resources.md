## External Research, Algorithms, and Documentation

***

For equations use [mathURL](mathurl.com) and paste the link (with a .png suffix) as an image. Only way GitHub will do equations nicely. 

Use numpy index slicing operations instead of explicit loops if at all possible

***

### Main Algorithmic Pathway
_Computational Physics_, Chapter 22 contains all of the algorithms used thus far. First, the initial position, momentum, and shape of a 2D wavepacket is given by:


![initial localization](http://mathurl.com/mgjmlrg.png)


The above equation can be used to set our wavepacket initial conditions across the 2D (and later 3D) lattice we're going to simulate the wavepacket in. It should be noted that the book is using atomic units for convenience, as should we. H_bar = 1 in this basis, for example. Our initial 2D box should be about 5.3 Angstroms length on each side for easy comparison.

To update the wavepacket's unusual waveform, we'll need to 'leapfrog' between updating the Real and Imaginary parts. Both parts can be separately used to calculate the probability later, so we should be good with either.


![update position](http://mathurl.com/m8vhdjy.png)  

![alpha](http://mathurl.com/kqkhns9.png)

For 2D, remove any mention of k and delete the last two terms with k+1 and k-1.

In any case, we've update the waveform for all time steps using this and numpy index slicing operations. Now we calculate the probability density measured at all positions for all time steps:


![probability density](http://mathurl.com/mh7usy6.png)


And there you go! Now we plot.

***

### Back-up Stepping Algorithm

Just in case we can't get the 'leapfrog' algorithm to work, we can individually calculate each axis with these:

![backup thing](http://mathurl.com/k8rlneu.png)  

![alpha](http://mathurl.com/kqkhns9.png)

