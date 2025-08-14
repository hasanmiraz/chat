  
![Image](https://media.discordapp.net/attachments/1348241703705772119/1394648774613405836/PXL_20250715_115540289.jpg?ex=6886bca3&is=68856b23&hm=aa5ae27cff54fc6d25a4dea49735a22a5cb0c7398a68720742fcb659a3931cb3&=&format=webp&width=514&height=385)

![[IMG_8480.jpeg]]
# Opinions
- It doesn't track gaze very well, probably because it's gaze tracking is rule-based, rather than model-based
- It's not very fine-tuneable
- Person detection is unreliable
# Info
 https://github.com/vladmandic/human 
- 2.7k stars - 3rd most overall if you search "gaze" in GitHub
- TypeScript using TensorFlow
- gaze detection with draw function: https://vladmandic.github.io/human/typedoc/interfaces/DrawOptions.html#drawgaze
	- also has age, gender and emotion prediction, among other features
	- will handle person detection for us
- MIT licence
- excellent documentation - big wiki: https://github.com/vladmandic/human/wiki
- it has many models, and the ability to choose alternatives - but no native implementation for using our own models
	- models: https://github.com/vladmandic/human/wiki/Models
	- models have different licences, including non-commercial licences, so you need to be careful
- Gaze detection is done with logic based on iris and facial landmarks (so it is not the most accurate)
- checks:
	- check if it is only cpu based - "compatible with WebGPU, WebGL, WASM, CPU backends"
	- check how the models codes are written, how to finetune (can't finetune)
	- check if they can be replicated in python