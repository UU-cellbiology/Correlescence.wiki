This is Java/ImageJ implementation of the paper:  
_"[Fast and accurate Polar Fourier transform](https://www-sciencedirect-com.proxy.library.uu.nl/science/article/pii/S1063520305001065)" by A.Averbuch, R.R.Coifman, D.L.Donoho, M.Elad, M.Israeli_,  
based on the published [Matlab code](https://elad.cs.technion.ac.il/software/?pn=260).  
 
This command works on one image. If the input image is not a square, it would be padded to a square shape that has even number of rows and columns (_N_ x _N_). It outputs two images (2 _N_ x 2 _N_):
1) Polar FFT complex and imaginary coefficients;
2) Power and phase.   


In the output image, the _Y_-axis represents the radius of the polar coordinates. The radius is equal to zero in the middle of the image, basically it changes from -_N_ to _N_-1.     
The _X_-axis represents the polar angle changing from 0 to π (pi). The zero angle is defined as 45 degrees angle made by drawing a line from top left corner of the original image (1,1) to the bottom right (N,N) rotating counterclockwise.  
See the illustrating image below (left-original image; right-power spectrum).  

### Examples
![FRFT](https://github.com/UU-cellbiology/Correlescence/assets/779131/757a2a83-7e80-49d4-b0f6-aeea5e92412a)
