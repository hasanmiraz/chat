Other [[NVIDIA Models]]

https://catalog.ngc.nvidia.com/orgs/nvidia/teams/tao/models/gazenet
- **Paper:** [[Krafka et al (2016) Eye tracking for everyone]]
# Set Up
Me asking ChatGPT if I should use [[Amazon Electric Compute Cloud (EC2)]] or SageMaker:

**Answer:**
**GazeNet is part of NVIDIA’s TAO Toolkit**, which is built to run on **Docker containers** with **NVIDIA GPU support** — and **not natively supported in SageMaker**.

You _could_ theoretically run TAO inside SageMaker's custom Docker containers, but that defeats the simplicity SageMaker offers.

> 🔥 **If you're working with GazeNet, EC2 is the right tool.**

# Inputs

|Input|Shape|Description|
|---|---|---|
|**Face image**|`224 × 224 × 1` (grayscale)|A cropped grayscale image of the full face|
|**Left eye image**|`224 × 224 × 1` (grayscale)|A cropped grayscale image of the left eye|
|**Right eye image**|`224 × 224 × 1` (grayscale)|A cropped grayscale image of the right eye|
|**Face grid**|`25 × 25 × 1` (binary mask)|A downsampled grid (0s and 1s) showing **where** the face is located in the original full-frame image|
- Source: https://catalog.ngc.nvidia.com/orgs/nvidia/teams/tao/models/gazenet Model Card

![](https://i.imgur.com/zv6exaX.png)
- From [[Krafka et al (2016) Eye tracking for everyone]]