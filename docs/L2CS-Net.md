IMPORTANT: the Gaze360 dataset used by this repo is bound by research licence. See github link: ![[Gaze detection#Gaze360]]

https://github.com/Ahmednull/L2CS-Net
- "official Pytorch implementation of L2CS-Net for gaze estimation and tracking"
- 404 stars
- MIT licence
- has pre-trained models to download
- demonstration gif looks really good
	- doesn't link to any documentation file though
- appears to use a model for gaze
```python
	# Predict 
	gaze_pitch, gaze_yaw = self.model(img)
	pitch_predicted = self.softmax(gaze_pitch)
	yaw_predicted = self.softmax(gaze_yaw)
```
# Architecture:
It calls face detection from the library: [[RetinaFace]]

Then it puts these cropped images through this ResNet model:
```python
def getArch(arch,bins):
# Base network structure
if arch == 'ResNet18':
	model = L2CS(torchvision.models.resnet.BasicBlock,[2, 2, 2, 2], bins)
elif arch == 'ResNet34':
	model = L2CS(torchvision.models.resnet.BasicBlock,[3, 4, 6, 3], bins)
elif arch == 'ResNet101':
	model = L2CS(torchvision.models.resnet.Bottleneck,[3, 4, 23, 3], bins)
elif arch == 'ResNet152':
	model = L2CS(torchvision.models.resnet.Bottleneck,[3, 8, 36, 3], bins)
else:
	if arch != 'ResNet50':
		print('Invalid value for architecture is passed! '
		'The default value of ResNet50 will be used instead!')
		model = L2CS( torchvision.models.resnet.Bottleneck, [3, 4, 6, 3], bins)
return model
```

```python
class L2CS(nn.Module):
	
	def __init__(self, block, layers, num_bins):
		self.inplanes = 64
		super(L2CS, self).__init__()
		self.conv1 = nn.Conv2d(3, 64, kernel_size=7, stride=2, padding=3,bias=False)
		self.bn1 = nn.BatchNorm2d(64)
		self.relu = nn.ReLU(inplace=True)
		self.maxpool = nn.MaxPool2d(kernel_size=3, stride=2, padding=1)
		self.layer1 = self._make_layer(block, 64, layers[0])
		self.layer2 = self._make_layer(block, 128, layers[1], stride=2)
		self.layer3 = self._make_layer(block, 256, layers[2], stride=2)
		self.layer4 = self._make_layer(block, 512, layers[3], stride=2)
		self.avgpool = nn.AdaptiveAvgPool2d((1, 1))
	
...

	def _make_layer(self, block, planes, blocks, stride=1):
		downsample = None
		if stride != 1 or self.inplanes != planes * block.expansion:
			downsample = nn.Sequential(
				nn.Conv2d(self.inplanes, planes * block.expansion,
					kernel_size=1, stride=stride, bias=False),
				nn.BatchNorm2d(planes * block.expansion),
			)
		
		layers = []
		layers.append(block(self.inplanes, planes, stride, downsample))
		self.inplanes = planes * block.expansion
		for i in range(1, blocks):
			layers.append(block(self.inplanes, planes))

...

return nn.Sequential(*layers)
	
	def forward(self, x):
		x = self.conv1(x)
		x = self.bn1(x)
		x = self.relu(x)
		x = self.maxpool(x)
	
		x = self.layer1(x)
		x = self.layer2(x)
		x = self.layer3(x)
		x = self.layer4(x)
		x = self.avgpool(x)
		x = x.view(x.size(0), -1)
```

The original [[Kellnhofer et al (2019) Gaze360 - Physically Unconstrained Gaze Estimation in the Wild]]