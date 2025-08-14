https://github.com/mpatacchiola/deepgaze
ChatGPT says: Predicts saliency, not user-specific gaze direction. Maybe it's wrong??

- current version: https://github.com/mpatacchiola/deepgaze/tree/2.0
- this is an open source library for face detection as well as gaze 
- 1.8k stars - 6th most overall if you search "gaze" on GitHub
- MIT licence
- I'm not sure if this estimates the gaze for us: "When the eye region is visible it is possible to estimate the **gaze direction**"
	- it doesn't explicitly list gaze detection in its list of models (maybe this is why it isn't listed in the "gaze tracking" list)
	- I think the estimation of gaze direction comes from CNNs analysing the image
- Python - based on OpenCV and TensorFlow