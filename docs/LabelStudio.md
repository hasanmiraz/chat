- An image annotation tool
- Installation: https://labelstud.io/guide/install#Install-using-pip
- uses the Apache 2.0 license which is a permissive licence

https://labelstud.io/guide/storage#Microsoft-Azure-Blob-storage
- how to configure storage
- otherwise it will fail when you try to upload a file that's too big
	- https://github.com/HumanSignal/label-studio/issues/6794 found that from this github issue

command: `LABEL_STUDIO_LOCAL_FILES_SERVING_ENABLED=true LABEL_STUDIO_LOCAL_FILES_DOCUMENT_ROOT=/Users/orieltabilo/Documents/LabelStudio/LS-files label-studio start`

https://labelstud.io/blog/label-studio-1-6-video-object-tracking-and-new-annotation-ui/.- annotation of videos
- https://labelstud.io/templates/video_object_detector.html
	- supported video formats are `mpeg4/H.264`, `webp` and `webm`
The template you need to include:
```XML
<View> <Header>Label the video:</Header> <Video name="video" value="$video" framerate="25.0"/> <VideoRectangle name="box" toName="video" /> <Labels name="videoLabels" toName="video" allowEmpty="true"> <Label value="Man" background="blue"/> <Label value="Woman" background="red"/> <Label value="Other" background="green"/> </Labels> </View>
```

https://community.labelstud.io/t/why-cant-the-panning-tool-work-in-video-object-detection-and-tracking/294/6
- SHIFT + Drag to pan the video while moving

https://github.com/HumanSignal/label-studio/issues/7111
- extremely annoying, can't delete annotations for single frames
# Set up
## Part 1: Install Label Studio
1. Create a new directory (folder) for LabelStudio, eg. `mkdir LabelStudio`
2. Inside this directory, make a virtual environment: `python3 -m venv venv` 
3. Activate the virtual environment: `source venv/bin/activate`
4. Download LabelStudio inside your virtual environment: `pip3 install label-studio`
## Part 2: Configure Local Storage
Video files are too big to upload into LabelStudio the straightforward way, so you will need to set up a subdirectory for them.
1. Inside your LabelStudio directory, create a subdirectory for your project files, eg. `mkdir LS-Winboard-files`
2. Put your video files inside this subdirectory.
3. Run this command (but fill in the path to your Label Studio directory first): `LABEL_STUDIO_LOCAL_FILES_SERVING_ENABLED=true LABEL_STUDIO_LOCAL_FILES_DOCUMENT_ROOT=absolute/path/to/LabelStudio label-studio start`. This will open up a window in your browser.
4. In the LabelStudio window, create a new project, and click "Save"
5. Open the project and navigate to "Settings" > "Cloud Storage"
6. Click "Add Source Storage" and select "Local Storage" from the dropdown. In the "Local path" field, put the absolute path to your project subdirectory: `absolute/path/to/LabelStudio/LS-Winboard-files`. Give it a title, and click "Save". (Don't click "Sync")
7. Write and save the following JSON with an entry for each video that you wish to annotate:
```JSON
[{
 "id": 1,
 "data": {
    "video": "/data/local-files/?d=LS-Winboard-files/video_filename.mp4"
}
}]
```
8. Navigate back to the main page for your project. Click "Import" and upload your JSON file. It will then list your videos as a tasks on the main page.
## Part 3: Configure the Video Labelling Interface
Open the task for your video. It will prompt you to configure the labelling interface. Browse and select the "Video Object Tracking" template. This interface can also be edited later in the Settings.
Now you are ready to begin annotating!