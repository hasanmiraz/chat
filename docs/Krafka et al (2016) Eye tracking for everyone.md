#paper
This paper was linked in the [[GazeNet]] documentation: https://catalog.ngc.nvidia.com/orgs/nvidia/teams/tao/models/gazenet

**Their project website:** https://gazecapture.csail.mit.edu/
- they have an error rate of 1.7cm and 2.5cm without calibration
- With calibration, this is reduced to 1.3cm and 2.5cm
- https://gazecapture.csail.mit.edu/explore.php demo here

https://openaccess.thecvf.com/content_cvpr_2016/papers/Krafka_Eye_Tracking_for_CVPR_2016_paper.pdf
![[Krafka_Eye_Tracking_for_CVPR_2016_paper.pdf]]
- Their model is called **iTracker**
- Setup (page 2181)
	- An initial learning rate of 0.001 was used, and after 75, 000 iterations, it was reduced to 0.0001
	- Similar to [[AlexNet]], used a momentum of 0.9 and weight decay of 0.005
	- Error: in cm from location of true fixation

![](https://i.imgur.com/oOoDQcm.png)
- distribution of error of iTracker

![](https://i.imgur.com/AZklJ0K.png)
- **growing the number of subjects is more important than growing the number of samples**
# Inputs
![](https://i.imgur.com/zv6exaX.png)
- Figure 5: Overview of iTracker, our eye tracking CNN. Inputs include left eye, right eye, and face images detected and cropped from the original frame (all of size 224 × 224). The face grid input is a binary mask used to indicate the location and size of the head within the frame (of size 25 × 25). The output is the distance, in centimeters, from the camera. CONV rep- resents convolutional layers (with filter size/number of kernels: CONV-E1,CONV-F1: 11 × 11/96, CONV-E2,CONV-F2: 5 × 5/256, CONV-E3,CONV-F3: 3 × 3/384, CONV-E4,CONV-F4: 1 × 1/64) while FC represents fully-connected layers (with sizes: FC-E1: 128, FC-F1: 128, FC-F2: 64, FC-FG1: 256, FC-FG2: 128, FC1: 128, FC2: 2). The exact model configuration is available on the project website.