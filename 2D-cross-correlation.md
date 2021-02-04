Again, for the general cross-correlation theory/explanation, I wrote two blog posts that could be helpful ([one](http://katpyxa.info/feedbacks/?p=328), [two](http://katpyxa.info/feedbacks/?p=379)). 

As an **input**, this command takes a single image or 8-,16-,32- bit image stack (only with time or only with Z, not both).

 
As an **output**, the command returns an image or a stack of normalized cross-correlations (32-bit). What is a [cross-correlation](https://en.wikipedia.org/wiki/Cross-correlation)? Basically, it is a measure of similarity between two images, as a function of the displacement of one image relative to the other (displacement along both _x_ and _y_, therefore 2D). So returned image or stack is basically 2D function of similarity depending on displacement along _x_ and _y_. This function is _normalized_, so it means, that it returns values in the range from **-1** (one image is inverted version of another) to **1** (two identical images). It is important to realize, that in returned images the origin of coordinates (or cross-correlation value corresponding to zero displacements in both _x_ and _y_) is located at the center of the generated image (see below for more detailed explanation).

To be continued...
