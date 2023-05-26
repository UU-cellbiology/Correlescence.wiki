Here live different tools that can be helpful sometimes.

## 2D FFT basics
This command can perform 2D FFT on images of arbitrary size (not power of 2 and not squared), **without padding**.   
For those (not power of 2) cases it uses [Bluestein's chirp Z-transform](https://en.wikipedia.org/wiki/Chirp_Z-transform) algorithm.  
If one of the image dimensions is equal to the power of 2, a regular [Cooley-Tukey FFT](https://en.wikipedia.org/wiki/Cooley%E2%80%93Tukey_FFT_algorithm) is used.  
The size of the output FFT image is equal to the size of the input image.

## Periodic-plus-smooth decomposition

This is Java/ImageJ implementation of periodic-plus-smooth decomposition of an image according to the paper  
_L. Moisan, [Periodic Plus Smooth Image Decomposition](https://doi.org/10.1007/s10851-010-0227-1), Journal of Mathematical Imaging and Vision 39(2), 161–179._  
Since it uses the above command, again, it works with images of arbitrary size and dimensions not equal to the power of 2.  
The basic idea is to modify the input image so its FFT does not produce non-periodic artifacts, like a central "cross".  
It is achieved by decomposing an input image into a sum of “periodic” and “smooth" components.  
So the output of the plugin is basically a stack of two images with these components.  
In the example illustration below, the top row shows an image (left) and its Fourier power spectrum (right).  
The bottom row shows only the periodic component of the same image (left) and its corresponding Fourier spectrum (right).   
Notice that the centered "cross" pattern of the spectrum disappears.   

![periodic_smooth](https://github.com/UU-cellbiology/Correlescence/assets/779131/61eadf82-a3a8-45e2-86a3-409625669183)

  


