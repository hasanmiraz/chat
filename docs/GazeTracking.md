https://github.com/antoinelame/GazeTracking
- webcam based eye-tracking system in Python
	- the only example code shows it running from webcam feed, but we should be able to modify it so that we can pass a video to it
	- not much documentation
- uses Dlib model (C++ library) for facial landmarks
	- gaze detection is logic based rather than model based. It probably won't be very good with faces at strange angles
	- cannot be fine-tuned
- supports only one face at a time, so we would need a pipeline to make it work
- 2.3k stars - 4th most overall if you search "gaze" on GitHub
- MIT licence

ChatGPT's suggested code to make it run from a video:
```python
import cv2
from gaze_tracking import GazeTracking

gaze = GazeTracking()

# Replace 'your_video.mp4' with your actual video file path
video = cv2.VideoCapture('your_video.mp4')

while video.isOpened():
    success, frame = video.read()
    if not success:
        break

    gaze.refresh(frame)
    new_frame = gaze.annotated_frame()
    text = ""

    if gaze.is_right():
        text = "Looking right"
    elif gaze.is_left():
        text = "Looking left"
    elif gaze.is_center():
        text = "Looking center"

    cv2.putText(new_frame, text, (60, 60), cv2.FONT_HERSHEY_DUPLEX, 2, (255, 0, 0), 2)
    cv2.imshow("Gaze Tracking on Video", new_frame)

    if cv2.waitKey(1) == 27:  # Press Esc to quit
        break

video.release()
cv2.destroyAllWindows()

```