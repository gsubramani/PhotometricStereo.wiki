# Photometric Stereo
by Ezhil Sivam and Guru Subramani
_Image credits - yale dataset 2_
_Sample Reconstruction - Ezhil Sivam_

## Running the matlab code: 
Use preProcessImages.m to preprocess your dataset. 
When you run the script the following happens:

1. An image of the first file is presented, select the region of the face so the image can crop accordingly. You need to select a square image so you need to use **SHIFT + CLICK and DRAG** to select a rectangular image. 
2. Next pick rectangular regions for the eyes with **CLICK and DRAG**. 
3. Pick points indicating which are the points that represent the face. This is like the magic wand tool used in some photoshop like software. Click a bunch of locations on the image corresponding to the skin on the face. Press enter when you are done. 
It should create a database file called default.mat. You can use this to run PhotometricStereo.m file.

Remember to change the file loaded so it corresponds to the right datafile. 

## Creating your own Dataset
It is easy to create your own dataset. 
This is what you will need:
* A fixed camera on a tripod preferably. 
* A reliable light source which you can move around. 
* A dark room to take the pictures in. 
* A very still person. 
Take as many images with different directions of light as you can. The more images you take the better results you will get. Have the person face the camera. Turn off the lights. Have a bright point light source, it could be the flashlight that comes on most phones these days, at different locations and take pictures. Make sure your friends eyes are open so it is easy to detect the specular spot on the eye. Save all the images in a folder and set the path to this directory in preProcessImages.m. Once you have done the Running matlab code part a 3d shape of the face will appear. 

### Issues:
Since this is more like prototype code rather than production code and was for a course project it is sloppy. If you are trying to get it working, then here are a few things you should look out for. Make sure you crop a SQUARE when selecting the mask. To do this use SHIFT+CLICK and DRAG. The shift is important since it will let you select square regions instead of the default rectangular region. Sometimes the specular spot might appear outside of the cornea region or may not appear at alive you errors. If you open up or view the loaded_data variable and manually change the values to the correct values then it should work. An easy way to check is to inspect the camera_dir variable. This contains all the found light directions. If your matrix has couplex numbers, it is incorrect. try to find the images that give your complex numbers and remove or correct them. 

# More information on the technique
Please refer to our project report. This will help you understand what is going on under the hood! Thanks for reading and getting this far!
