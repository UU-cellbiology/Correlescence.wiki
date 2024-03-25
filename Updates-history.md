## 0.0.7
- for [[Temporal ICS]] analysis, added an option to find the first or the highest auto-CC peak, all output stack with positions of all;
- performed mavenization of the project;
- added cross-correlation value output to Results table when using [[2D cross correlation]];

## 0.0.6
- to [[Temporal ICS]] added an option to handle the case when maximum was not found;

## 0.0.5
- added [[Temporal ICS]] option;
- added fast polar Fourier transform option;
- added FFT tools;

## 0.0.4 
- cross-correlation map is cropped to image size;
- added a possibility to limit maximum shift in X and Y for the drift correction;
- kymograph splitting similar to this [this published paper](https://sites.google.com/site/kymographanalysis/), but with a threshold to the minimal speed of movement;
- split movie to "left-to-right", "right-to-left" and static components;
- random progress bar during correlation calculation is substituted to proper one;

## 0.0.3
- added [[2D STICS (space,time)]];
- added cumulative drift values to Results table + changed column names;

## 0.0.2
- fixed bug using 32-bit images;
- added "autocorrelation" option;

## 0.0.1
- first public release;
- 2D cross correlation only available;