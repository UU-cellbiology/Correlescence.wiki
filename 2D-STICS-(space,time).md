For the theory/introduction to spatiotemporal image correlation spectroscopy (STICS), I would recommend these papers ([one](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1305507/), [two](https://www.pnas.org/content/110/30/12307)). 

As an **input**, this command takes an 8-,16-,32- bit image stack (only with time or only with Z, not both). It is assumed that the z-axis corresponds to time.

As an **output** it generates average _x_,_y_ [[2D cross correlation]] maps for different values of _time delay_. 

For example, we have a stack with N frames, labeled as 1,2,3..N. If _time delay_ value is equal to 3, the command will calculate 2D cross-correlation maps between all image pairs (1,4), (2,5), (3,6)...(N-3,N) and average their values at each pixel (at each displacement).

So as output this command will provide a 32-bit stack with those average normalized cross-correlation values for time delays in the range from 0 to specified maximum value (in frames):


![2D_STICS dialog](http://katpyxa.info/software/Correlescence/2D_STICS_param.png)

The values of corresponding time delays are shown as image names in the stack. The origin of coordinates in the output images is calibrated similarly to [2D cross-correlation](https://github.com/ekatrukha/Correlescence/wiki/2D-cross-correlation#output).

In general, this analysis can be improved by some pre-filtering/cleaning of the stack, like background subtraction or immobile fraction removal. This is not provided in the current plugin, you have to do it yourself in ImageJ/FIJI with macros.

There are alternative plugins for this purpose with more functionality, (for example [MICS](https://imagejdocu.tudor.lu/plugin/analysis/microscope_image_correlation_spectroscopy/start)). 

The current plugin was written mostly for the purpose of self-education (but it still works fine).