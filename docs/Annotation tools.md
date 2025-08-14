# Criteria
1. Open source and free
2. Can easily annotate videos
3. Exports to YOLO format
4. Easy onboarding for the less technical members of our team
# Platforms
- https://roboflow.com/ - [[Roboflow]] ChatGPT recommends and says that this is free for small projects
	- 30 credits per month
- https://www.reddit.com/r/computervision/comments/163ev94/annotating_videos_for_object_detection_with_yolov7/ this Reddit forum has some suggestions
	- https://www.ccoderun.ca/darkmark/Summary.html#DarkMarkImportVideoFrames - DarkMark import video frames
	- https://www.ccoderun.ca/programming/darknet_faq/#what_software_is_used - there is no download button. Instead it requires you to download the Darknet framework for YOLO
	- [https://youtu.be/JSgDs0XXz8M](https://youtu.be/JSgDs0XXz8M)
- https://humansintheloop.org/10-of-the-best-open-source-annotation-tools-for-computer-vision/?utm_term=&utm_campaign=Humans+in+the+Loop+Brand+Campaign&utm_source=adwords&utm_medium=ppc&hsa_acc=7694807070&hsa_cam=17031828146&hsa_grp=139977411321&hsa_ad=596553673906&hsa_src=g&hsa_tgt=dsa-19959388920&hsa_kw=&hsa_mt=&hsa_net=adwords&hsa_ver=3&gad_source=1&gad_campaignid=17031828146&gbraid=0AAAAAByRDAB_CxT7CuT_Dz9Swfq01ZMnz&gclid=Cj0KCQjw64jDBhDXARIsABkk8J6aMiLpSqUxoQx3C1iE5mLywqqE8cRNCTzdoT8YWdysNxhBjh2TlkUaAukKEALw_wcB - a list of open source annotation tools
	- [[LabelStudio]] - https://labelstud.io/playground/ - their favourite one
		- they're impressed by its versatility
		- it has a pre-labelling option that can pre-label data based on an existing machine learning model
		- vibrant community of users
		- https://labelstud.io/blog/label-studio-1-6-video-object-tracking-and-new-annotation-ui/ support for video
			- https://www.youtube.com/watch?v=3KshNyjgbNA tutorial
		- requires config for direct YOLO export
			- https://labelstud.io/integrations/machine-learning/yolo/ can be done with Ultralytics
	- DiffGram https://diffgram.readme.io/docs/what-is-%% diffgram
		- supports lots of different kinds of spatial annotation, eg. bounding boxes, cuboids, segmentation, keypoints 
		- supports both image and video
		- https://diffgram.readme.io/docs/video-introduction - how to annotate a video
		- https://diffgram.readme.io/docs/export-format - doesn't seem to export to YOLO format
	- Labellmg https://pypi.org/project/labelImg/
		- only supports bounding boxes
		- supports many different operating system
		- has a Python library
		- supports YOLO format
	- CVAT https://www.cvat.ai/
		- does not have the most inuitive UI
		- powerful and up to date features
		- runs in Chrome
		- ChatGPT says that it is big and heavy
		- https://www.youtube.com/watch?v=FLIBzzqu7hQ annotations for videos
		- https://www.cvat.ai/resources/blog/cvat-export-yolov8-windows CVAT does not directly support YOLO format
			- https://docs.ultralytics.com/datasets/detect/#what-is-the-ultralytics-yolo-dataset-format-and-how-to-structure-it Ultralytics tool to turn COCO format into YOLO
		- https://www.qwanteos.com/comparing-cvat-and-label-studio supports CVAT for video interpolation
	- ImageTagger https://github.com/bit-bots/imagetagger
		- requires setup - postgresql! NOPE
		- platform is designed so that the labelling procedure is as intuitive and quick as possible
		- labelled with bounding boxes, polygons, lines and keypoints
		- developed by Niklas Fielder from the Department of Informatics at the University of Hamburg for the Robot World Cup
	- LabelMe
		- made by MIT in 2008
		- considered industry classic
		- "we cannot create any new labelme accounts"
	- VIA
		- simple, lightweight
		- offline on HTML browser
		- boxes, circles, ellipses, polygons, keypoints and lines
		- supports CSV and JSON exporting
		- ChatGPT says it does not export natively to YOLO format
	- Make Sense https://www.makesense.ai/
		- great UI
		- works online (I would rather download it)
		- they do not store images online and there are no privacy concerns
		- it can automate some annotation
		- released in 2019 by Piotr Skalski
	- COCO Annotator
		- web-based image segmentation tool
		- COCO format
	- Dataturks
		- purchased by Wallmart, now free to use
		- allows for free form polygons to be drawn for image masks
		- supports image classification through polygon labels
		- exports in VOC, tensorflow and keras formats
# Choice
**LabelStudio**
- Apache 2.0 permissive licence
- while CVAT has been the open source frontrunner in video interpolation for a long time, LabelStudio has recently added video interpolation since v1.6
- It still doesn't support YOLO, but there is a python script to address this gap
- better UI, easier onboarding for the less technical members of our team
# Annotation Format
https://medium.com/@BasicAI-Inc/data-annotation-for-yolo-model-training-techniques-and-best-practices-ad54bf0c695a
- each image has a txt file listing all objects with their class and bounding box info:
	- `<object-class> <x_center> <y_center> <width> <height>`