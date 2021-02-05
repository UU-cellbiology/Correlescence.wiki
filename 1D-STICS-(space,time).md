This command basically is the same as [[2D STICS (space,time)]], but as an **input** it takes a single 8-,16-,32-bit image (kymograph). It assumes that in this image _**y**_-axis corresponds to time, while _**x**_-axis is a space.

As an **output** it generates an image where **x**-axis corresponds to the normalized cross-correlation in space direction averaged over a time delay specified by **_y_**-axis coordinate (time). The origin of coordinates in the output image is calibrated similarly to [2D cross-correlation](https://github.com/ekatrukha/Correlescence/wiki/2D-cross-correlation#output).

