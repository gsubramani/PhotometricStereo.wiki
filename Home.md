# Photometric Stereo
_Image credits - yale dataset 2_

Running the matlab code: 
Use preProcessImages.m to preprocess your dataset. 
When you run the script the following happens:

1. An image of the first file is presented, select the region of the face so the image can crop accordingly. You need to select a square image so you need to use **SHIFT + CLICK and DRAG** to select a rectangular image. 
2. Next pick rectangular regions for the eyes with **CLICK and DRAG**. 
3. Pick points indicating which are the points that represent the face. This is like the magic wand tool used in some photoshop like software. Click a bunch of locations on the image corresponding to the skin on the face. Press enter when you are done. 
It should create a database file called default.mat. You can use this to run PhotometricStereo.m file.