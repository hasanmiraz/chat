#feature
## Work Plan
- we are choosing [[L2CS-Net]]
- this model is updating the gaze direction in every frame, we need to set a cooldown time for the update eg. update the direction of the gaze in every 1.5s, two methods can be used here: 
	- average out all the values from every frame of 1.5s and use that as a result of direction
	- most frequent data. in the 1.5 seconds there will be 45 data of gazing point, among those which ever has the most frequent cluster we can take the average value of that cluster.
- define where the person needs to look at for it to be count as gazing.
	- define a line in the image/video which will indicate the placement of the adboard.
	- if the line from the gaze intersects with the line of the adboard then count it as gazing
	- otherwise not gazing
- start a counter for the gaze time.
- stop when the gaze line is not intersecting with the defined line
- record that for the whole video and create a json data.
	``` json
	{
		datetime: "datetime",
		person: {
			id: "person hash",
		},
		engagement_time: "increment of 1.5s"
	}
	```
# Tools
## We Have Looked Into:
- [[L2CS-Net]] - worked very well. With fine tuning, it could work well.
- [[GazeNet]] - enterprise grade, so apparently very good. It requires NVIDIA hardware and software to run.
## ChatGPT Rankings
| Rank | Tool               | Accuracy (angular error) | Notes                                                                               | Licence                                  |
| ---- | ------------------ | ------------------------ | ----------------------------------------------------------------------------------- | ---------------------------------------- |
| 🥇 1 | **NVIDIA GazeNet** | ✅ **2–4°**               | 3D gaze vector + PoR, high FPS, trained on large datasets, deployable with TensorRT | Proprietary                              |
| 🥈 2 | **L2CS-Net**       | ✅ **3–4°**               | SOTA on MPIIGaze; deep model; trainable; yaw & pitch vector output                  | MIT                                      |
| 🥉 3 | **GazeML**         | ⚠️ ~6–10° (calibrated)   | Good for calibrated setups; not deep learning–based, but modular                    | MIT                                      |
| 4️⃣  | **Human**          | ⚠️ ~10–15° (estimated)   | Gaze estimation is experimental; coarse and inconsistent without head tracking      | MIT (models may have different licences) |
| 5️⃣  | **GazeTracking**   | ❌ Often >15°             | Rule-based; unreliable under head movement, occlusion, or lighting changes          | MIT                                      |
| 🚫   | **DeepGaze**       | ❌ Not a gaze estimator   | Predicts saliency, not user-specific gaze direction                                 | MIT                                      |

## Permissive Licence
https://github.com/topics/gaze-tracking - A big list of libraries on GitHub
### [[L2CS-Net]]
- https://github.com/Ahmednull/L2CS-Net
- "official Pytorch implementation of L2CS-Net for gaze estimation and tracking"
### [[Human]]
 https://github.com/vladmandic/human 
- draws a face grid - uses heuristics to calculate gaze - it jumps around a lot
### [[GazeTracking]]
https://github.com/antoinelame/GazeTracking
- webcam based eye-tracking system in Python
- logic based gaze tracking
### [[DeepGaze]]
- https://github.com/mpatacchiola/deepgaze
- open source library for face-detection
- ChatGPT says that this predicts face detection rather than gaze (but maybe it's wrong??)
### [[GazeML]]
-  https://github.com/swook/GazeML
- Tensorflow based framework for gaze estimation
### MediaPipe
If we use eye detection models, we can calculate gaze ourselves
- https://github.com/google-ai-edge/mediapipe MediaPipe
	- 30.7k stars
	- written in C++ but the library supports Python
### DeepEye
Pupil detection
- https://github.com/Fjaviervera/DeepEye
	- uses deep CNNs
## Proprietary Licence
### [[GazeNet]]
-  [https://catalog.ngc.nvidia.com/orgs/nvidia/teams/tao/models/gazenet](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/tao/models/gazenet "https://catalog.ngc.nvidia.com/orgs/nvidia/teams/tao/models/gazenet")
- it says "This model can only be used with NVIDIA hardware and software"
- uses TAO - "Train Adapt Optimise" toolkit
### [[Roboflow]]
https://blog.roboflow.com/gaze-direction-position/
- Roboflow is paid and you can only use a certaidn amount for free
### WebGazer
https://github.com/brownhci/WebGazer
- 3.7k stars - 2nd most stars if you search "gaze" on GitHub
- commercial licence
- used for tracking eye position on websites
## CopyLeft Licence
### PyGaze
https://github.com/esdalmaijer/PyGaze
- 721 stars
- Eye tracking
- GPL 3 licence (would make our product open source)
- https://www.pygaze.org/
- http://www.pygaze.org/documentation/ - documentation
### EyeGestures
https://github.com/NativeSensors/EyeGestures
- GPL 3
- 385 stars
### Gaze Detection
https://github.com/charliegerard/gaze-detection
- GPL 3
- 633 stars
## Non-Commercial (we can't use)
### OpenFace
https://github.com/TadasBaltrusaitis/OpenFace
- 7.3k stars - most stars of all libraries if you search "gaze" in GitHub
- commercial licence!
	- "ACADEMIC OR NON-PROFIT ORGANIZATION NONCOMMERCIAL RESEARCH USE ONLY"
### GazeCapture
https://github.com/CSAILVision/GazeCapture
- 1k stars - 12th most stars if you search "gaze" on GitHub
- research purposes only
### ETH-XGaze
https://github.com/xucong-zhang/ETH-XGaze
- official implementation of ETH-XGaze dataset baseline
- 211 stars
- non-commercial share alike licence
### rt-gene
 https://github.com/Tobias-Fischer/rt_gene 
 - 417 stars - 25th most stars if you search "gaze" on GitHub)
 - NonCommercial ShareAlike licence
 - the used special glasses to film the eyes and get ground truth, then removed the eye glasses with GAN
 - mentioned in [[Gaze Video]]
### Gaze360
https://github.com/yihuacheng/Gaze360
- Gaze360, a pytorch implementation of the [[Kellnhofer et al (2019) Gaze360 - Physically Unconstrained Gaze Estimation in the Wild]]
> "The Licensed Material will only be used for research purposes and will not be used nor included in commercial applications in any form (such as original files, encrypted files, files containing extracted features, models trained on dataset, other derivative works, etc)."
### iTracker
https://github.com/CSAILVision/GazeCapture?tab=readme-ov-file
- the model from  [[Krafka et al (2016) Eye tracking for everyone]]
# Explainers
### LearnOpenCV.com: Gaze Tracking
https://learnopencv.com/gaze-tracking/
- Very good primer - 30min video: [[Gaze Video]]
- https://pupil-labs.com/ open source eye tracking (using some glasses - so not for us)
- https://arxiv.org/abs/1805.03064 Recurrent CNN for 3D Gaze Estimation using Appearance and Shape 
- https://github.com/Tobias-Fischer/rt_gene they mentioned this in the video (see above)
### Ultralytics: Exploring how computer vision can be used for gaze
https://www.ultralytics.com/blog/exploring-how-computer-vision-can-be-used-for-gaze-detection
- Main take away: YOLO can be used to detect faces and eyes and other models can process gaze (we already know this)
# Papers
### Object Aware Gaze Target Detection
https://openaccess.thecvf.com/content/ICCV2023/papers/Tonini_Object-aware_Gaze_Target_Detection_ICCV_2023_paper.pdf
- Object Aware Gaze Target Detection
### Automatic Gaze Analysis: A Survey of Deep Learning based Approaches
https://arxiv.org/pdf/2108.05479
- Automatic Gaze Analysis: A Survey of Deep Learning based Approaches
### Awesome Gaze Estimation
https://github.com/cvlab-uob/Awesome-Gaze-Estimation
- list of papers about gaze estimation