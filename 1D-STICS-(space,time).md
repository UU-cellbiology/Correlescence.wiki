This command basically is the same as [[2D STICS (space,time)]], but as an **input** it takes a single 8-,16-,32-bit image (kymograph). It assumes that in this image _**y**_-axis corresponds to time, while _**x**_-axis is a space.

As an **output** it generates an image where **x**-axis corresponds to the normalized cross-correlation in space direction averaged over a time delay specified by **_y_**-axis coordinate (time). The origin of coordinates in the output image is calibrated similarly to [2D cross-correlation](https://github.com/ekatrukha/Correlescence/wiki/2D-cross-correlation#output).

In this command, there are two normalization methods applied to the denominator of cross-correlation function. It is either sum of all pixels, or sum of overlapping area under the current _x_-shift value. 

This kind of approach is helpful for the analysis of kymographs (in microscopy vesicle transport field), where the density of moving particles is too high (too crowded). For example, see [this](https://pure.uva.nl/ws/files/20688393/Correlation_imaging_reveals_specific_crowding_dynamics.pdf) or [this](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0228930) publications.
