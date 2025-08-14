**Link:** https://www.youtube.com/watch?v=-lmc2-podgQ
# Embedded Video
<iframe width="560" height="315" src="https://www.youtube.com/embed/-lmc2-podgQ?si=oj4EsRFyndL_llUe" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
# Notes
![](https://i.imgur.com/tsMN3bx.png)
- talks about two gaze tracking situations:
	- a person is looking at a screen, and you find where on the screen they are looking
	- a person has a wearable device with a camera looking at the eyes
	- (neither of these are quite our scenario)

![](https://i.imgur.com/84bVigc.png)
- it is possible to take a bounding box around the eye, to figure out the point where the person is looking.
	- but this would require collecting ground truth about the exact point at which a person is looking.

![](https://i.imgur.com/VMLWPun.png)
![](https://i.imgur.com/raIrPl2.png)
- Pupil detection - there are different algorithms for detecting the pupil
	- Dark pupil - the camera and the light source are located at different locations so the pupil is dark
	- Bright pupil - the camera and the light source are co-located so the pupil is light - this is seen in "red eye"

![](https://i.imgur.com/csCCE6E.png)
- If the camera is not located head on from the person - the image is tilted and there is less accuracy.

- Pupil detection challenges
	- viewpoint
	- glasses
	- partially closed eyes
	- eye lashes
	- variation in natural eye shapes
	- image quality
	- lighting
## Algorithms
![](https://i.imgur.com/Pl3S8yL.png)
- Pupil detection algorithms
	- Classical: edge detection, ellipse fitting, low level vision
	- Deep learning: CNN based, eg. NVGaze (Nvidia)

![](https://i.imgur.com/hUaFQL2.png)
- Visual gaze is determined by the fovea at the back of the eye (not the optical axis)
- visual axis is impossible to estimate directly, so user specific calibration is needed - usually 5 degrees.

![](https://i.imgur.com/McbS2hI.png)
- you calibrate the offset for each user

![](https://i.imgur.com/nErYBJC.png)
- light bounces off the cornea (the clear disk in front of the pupil) to the camera. The line connecting the pupil to the corneal reflection can be very informative in estimating gaze.

![](https://i.imgur.com/Df8RnqA.png)
- There is a whole family of algorithms called [[Pupil Centre Corneal Reflection (PCCR)]] which use this arrow to detect gaze

![](https://i.imgur.com/OKKi88p.png)
- there are many features of eyes that can be used together

![](https://i.imgur.com/bfULpkq.png)
- Gaze mapping

![](https://i.imgur.com/LycUuNq.png)
- make a 3D geometric model, and estimate the parameters of those models

![](https://i.imgur.com/Av62zRw.png)
- 2D regression based models - do not explicitly model geometry

![](https://i.imgur.com/jTXNEfv.png)
- put lights on the edges of the screen

![](https://i.imgur.com/okW4FwN.png)

![](https://i.imgur.com/bahPBRn.png)
- appearance - recreate the appearance of the eye
	- estimate gaze using offset

![](https://i.imgur.com/yGyWpM0.png)
## Synthetic Datasets
![](https://i.imgur.com/IkKG5sh.png)
- Syntheseyes (2015) - synthetic data

![](https://i.imgur.com/4hf1CR4.png)
- Unity eyes (2016)
	- a massive dataset of 1 million synthetic images

![](https://i.imgur.com/MQPISTH.png)
- NVGaze is a massive dataset
- not RGB images but IR images
- they have released a real dataset consisting of 35 people

![](https://i.imgur.com/rN8bB2e.png)
- Simgan (2016)
	- they used unlabelled real images and using GANs they were able to refine them
## Real Datasets
![](https://i.imgur.com/LZg5OUa.png)
- UTMultiview (2013)
- from this real sets, they create many synthetic datasets
	- they re-render the person's face using 144 virtual cameras

![](https://i.imgur.com/8Dct2y2.png)
- Eyediap (2014)
- there was a 3D orange ball in the image

![](https://i.imgur.com/nfq2vf4.png)
- MPIIGAZE (2015)
- user was asked to look at patterns every 10 minutes
- limited to laptops

![](https://i.imgur.com/PD3m7rY.png)
- GAZECAPTURE (2016)
- Crowdsourcing
- Using Amazon's Mechanical Turk, they used all these people to take part in the gaze detection dataset

![](https://i.imgur.com/ljSs5lo.png)
- RT-Gene (2018)
- labelled training images

![](https://i.imgur.com/ajE4cLq.png)
- eye tracking glasses
- they used GAN to remove glasses from the faces

![](https://i.imgur.com/fwKktFb.png)

![](https://i.imgur.com/RyUcxKY.png)
- Openeds (2019)
- semantic segmentation of different eye regions at pixel level

![](https://i.imgur.com/uFihNor.png)
- eye topography
## Algorithmic Trends
![](https://i.imgur.com/uHPYJQU.png)
- this is a paper
- makes decisions based on temporal data
- uses the entire face to estimate gaze
- each frame goes through a CNN and then the RNN uses temporal data

![](https://i.imgur.com/jkF8GyJ.png)
- Wollaston's effect is that the gaze changes based on how a face is drawn even if the eyes do not change
## Summary of Trends
1. Large Synthetic Datasets
2. Application Specific Datasets
3. Crowd Sourcing + Automatic Annotation for Real Data
4. Sensor heavy for real ground truth
5. Full face + facial features
6. CNN/RNN for free-form gaze tracking