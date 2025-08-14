This is a container that is used to run [[NVIDIA Models]]. According to NVIDIA's licence terms, we are legally bound to use NVIDIA's models with Toolkit (and I'm guessing they wouldn't work without it either).
# Installation
1. Install some pre-requisites and run some configuration commands that TAO needs (I got this through trial and error). Then log out and log back in.
	- I haven't tested this fully so potentially some of these steps may need to be done after following steps, but try it.
```bash
# Update all of your packages first
sudo apt-get update

# Install docker
curl -fsSL https://get.docker.com | sudo sh

# install nvidia-docker 2 (haven't tested this particular step)
sudo apt-get install -y nvidia-docker2

# install pip3
sudo apt install python3-pip

# add your user to docker
sudo usermod -a -G docker ubuntu

# log in to NVIDIA NGC Container using our unique API key
docker login nvcr.io -u '$oauthtoken' -p Y2RocXJjY2cwZ3AyNGRzNmtjdGl1MHBhdWU6YTFiMzZiMDktMjA4Ni00MTcxLWIzMGQtZDRhZTljMTI3MTAy

# Add .local/bin folder to path
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# log out and log back in for the changes to take effect
exit
```

2. Install the NVIDIA GPU driver (this is mentioned as a prerequisite for NVIDIA's Container Toolkit in https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
```bash
# install NVIDIA's recommended driver: 575-open
# this is recommended for both Ubuntu kernels 24.04 and 22.04
sudo apt-get install -y nvidia-driver-575-open
sudo apt-get update

# reboot your system
# (This will kick you out. You need to ssh in again, but maybe wait 2 minutes for it to start up)
sudo reboot

# if it installed successfully, the following command should give you a table
nvidia-smi
```

3. Install NVIDIA's Container Toolkit by following these instructions: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
```bash
# Configure the production repo
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update

# Intstall NVIDIA Container Toolkit packages
export NVIDIA_CONTAINER_TOOLKIT_VERSION=1.17.8-1
  sudo apt-get install -y \
      nvidia-container-toolkit=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      nvidia-container-toolkit-base=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      libnvidia-container-tools=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
      libnvidia-container1=${NVIDIA_CONTAINER_TOOLKIT_VERSION}

# Congifure Docker to use NVIDIA runtime
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# Sanity check: Verify that Docker can see the NVIDIA runtime
docker info | sed -n '/Runtimes/,/Default Runtime/p'

# Sanity check: should see a table 
# (or it will download CUDA and then show you a table)
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

4. Install the NGC CLI to download models (https://docs.ngc.nvidia.com/cli/cmd.html)
```bash
sudo apt-get update

# install wget
sudo apt-get install -y unzip wget

# install and unzip NGC CLI
wget https://ngc.nvidia.com/downloads/ngccli_cat_linux.zip
unzip ngccli_cat_linux.zip

# Move the folder to a stable location
# (-R means "recursively", so it changes file permissions to all the files and subfolders inside it)
sudo mv ngc-cli /opt/ngc-cli
sudo chmod -R a+rx /opt/ngc-cli

# (I will also move the markdown file to that same location)
sudo mv ngc-cli.md5 /opt/ngc-cli

# Create a symlink so you can call `ngc` from anywhere
sudo ln -s /opt/ngc-cli/ngc /usr/local/bin/ngc

# Make sure the binary can see its companion libs for this session
export LD_LIBRARY_PATH=/opt/ngc-cli:$LD_LIBRARY_PATH
```

Run this command, then follow the instructions to enter the API key (see below)
```bash
ngc config set
```
# Troubleshooting Documentation
https://www.youtube.com/watch?v=kErfKDZ50To
<iframe width="560" height="315" src="https://www.youtube.com/embed/kErfKDZ50To?si=sWV5MuWnQjxAR2qf" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Installing NVIDIA's Container Toolkit from URL
This is the command for installing NVIDIA's Container Toolkit in the above video:
![](https://i.imgur.com/Na7t2US.png)

Originally I tried what the video says:
```bash
# set up a distribution variable
distribution=$(. /etc/os-release; echo $ID$VERSION_ID)

# curl nvidia docker
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \
&& curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
```

The Response was:
```text
OK
# Unsupported distribution!
# Check https://nvidia.github.io/nvidia-docker
```

Since my distribution is definitely Ubuntu 24.04, this doesn't make sense, since it should be supported according to the support for drivers above.

## Installing the Driver
___
If you can run `nvidia-smi`, then that means the GPU driver is installed, otherwise, you need to install the driver yourself. The GPU driver is required for TAO to be able to access the GPU.

The following is ChatGPT:
**🧾Step 1: Add NVIDIA's official driver PPA**
```bash
sudo add-apt-repository ppa:graphics-drivers/ppa -y 
sudo apt-get update
```

---
**🧾 Step 2: Install the driver**
Use the latest tested version (e.g., 535):
``` bash
sudo apt-get install -y nvidia-driver-535
```
You can replace `535` with a different version if needed — use `ubuntu-drivers devices` to see what's recommended.

---
**🧾 Step 3: Reboot your EC2 instance**
`sudo reboot`
Then reconnect with SSH.

---
**🧾 Step 4: Verify installation**
After reconnecting:
`nvidia-smi`
This command should show the GPU name (like Tesla T4), driver version, and usage stats.  
If it works, you're ready to install the **NVIDIA Container Toolkit**.
### Installation Failed Due to Kernel Incompatibility
**IMPORTANT**: NVIDIA's drivers are only supported up to kernel 6.8 on Ubuntu 24.04 (which is the one I was using): ![](https://i.imgur.com/q20RWWX.png)
- Source: Under the heading **Supported Precompiled Drivers** in https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/platform-support.html#:~:text=The%20Kubernetes%20community%20only%20supports,such%20as%20Red%20Hat%20OpenShift.&text=For%20Ubuntu%2022.04%20LTS%2C%20kernel,to%20an%20unsupported%20kernel%20version.&text=Non%2Dprecompiled%20driver%20containers%20for,available%20for%20ARM%20based%20systems.&text=Red%20Hat%20OpenShift%20Container%20Platform,A100%2C%20H100%2C%20and%20H200 
- As a result, I kept getting this error: https://github.com/NVIDIA/open-gpu-kernel-modules/issues/642
### Solution: Try More Recent Driver
The one ChatGPT suggested to me had compatibility issues. 
I ran the command `ubuntu-drivers devices` (I had to install this command first), and it recommended me: `nvidia-driver-575-open`

Success!!!
# Manual Installation of TAO (Not Using)
Instructions in this video (but I'm not using them): https://docs.nvidia.com/tao/tao-toolkit/text/quick_start_guide/index.html.

This is just the start. There are many more instructions.
```bash
# run the configure command to ensure it's going to use the right runtime
sudo nvidia-ctk runtime configure --runtime=docker

# install kubernetes CTL
# currently troubleshooting this as it seems broken
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl

chmod +x kubectl
```
# TAO Tutorials repo
Clone the repo to set up the TAO toolkit tutorials https://docs.nvidia.com/tao/tao-toolkit/text/quick_start_guide/index.html (this might be uneccessary)
```bash
# git clone the TAO helper
git clone https://github.com/NVIDIA/tao_tutorials.git
```

- navigate to `tao_tutorials > setup`
- finally run the setup script
```bash
# run setup script
bash quickstart_launcher.sh --install
```
# Account Details
Username: `WinboardUOW-1`
API Key: `Y2RocXJjY2cwZ3AyNGRzNmtjdGl1MHBhdWU6YTFiMzZiMDktMjA4Ni00MTcxLWIzMGQtZDRhZTljMTI3MTAy`
