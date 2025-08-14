- An Amazon service for cloud compute
- See the Amazon service for storage: [[Amazon Simple Storage Service (S3)]]
# Error Message
```
Instance launch failed You have requested more vCPU capacity than your current vCPU limit of 0 allows for the instance bucket that the specified instance type belongs to.
```
# ChatGPT's advice
- use Ubuntu 20.04 operating system or Deep Learning AMI (latter seems easier so I'm going with that)
- select `g4dn.xlarge` for instance or `g5.xlarge` for training
- You can start with 30gigs for just deployment and 100gigs for training
- ChatGPT says that ED25519 is better than RSA because it is faster, smaller and more secure. RSA is older and more widely supported. - See [[Amazon Electric Compute Cloud (EC2)#Ed25519 vs RSA]]
- when you click Launch Instance the first time, and start filling out your details, it doesn't charge you, but then when you click "Launch instance" the second time, it actually does charge you per second.
- Go with OpenSSH, not PuTTY
- Afterwards, set up users for all of the people that you want to connect to this server (including yourself)
# Tutorials
https://www.youtube.com/watch?v=YH_DVenJHII
<iframe width="560" height="315" src="https://www.youtube.com/embed/YH_DVenJHII?si=SrCOl0q5JuoBrQmY" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

- Helped me set it up
- You only "rent" it when you use it - setting an instance
- it's easy to scale, reliable, easy to use with other services, only pay for what you use
- MAKE SURE TO TERMINATE YOUR SESSION WHEN YOU FINISH SO THAT YOU STOP GETTING CHARGED
	- If you just Stop Instance, you won't be charged for compute but you will still be charged for storage

https://www.youtube.com/watch?v=8TlukLu11Yo
<iframe width="560" height="315" src="https://www.youtube.com/embed/8TlukLu11Yo?si=yclbTuvmF_byqyK6" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

- This is a more theoretical overview of EC2. Very good video to understand a bit more of what's going on
- EC2 provides secure and resizable compute capacity in the cloud
Steps to create an EC2 instance
1. Choose an AMI ("Amazon Machine Image")
	- pick the operating system - in our case Ubuntu
	- also software packages, volume information, access permissions
	- can be predefined or custom - you can get custom AMIs from AMI Marketplace
2. Choose an instance type (hardware)
	- Compute Optimised - for when you need lots of computing power
	- Memory Optimised - for when you need memory caching
	- GPU Enabled
	- Storage Optimised
	- General Purpose - things are balanced
	- these are fixed and cannot be altered
3. Configure the instance
	- how many instances, which subnet?
	- purchasing, billing options
	- public IP address? IAM role?
	- shutdown behaviour?
	- can add advanced details - can bootstrap shell scripts
4. Add storage
	- Ephemeral storage (free)
	- Amazon Elastic Block Store (permanent and paid)
	- Amazon S3
	- Volume Type: provisioned volume, general purpose volume, magnet volume
	- Where will the disk be mounted?
5. Add tags
	- names to identify it, like which team it belongs to
	- essential for when there are 800 instances for example
6. Configure security groups
	- allow or deny connections based on port number and IPA address
7. Review
- Remember to make a key pair. The user downloads the private key.
- PuTTY is used to access Linux instances (but ChatGPT says that OpenSSH is much better)
- In their example use case of regularly notifying a users about newsletters, every time new content is made:
	- go to SNS and create a topic, which is made public
	- add subscribers
	- create a bucket in S3
	- set up an event in S3 relating it with SNS
	- sync the S3 bucket and the AWS instance
# IP Addressing
#watchLater
https://www.youtube.com/watch?v=kRDtwr1dPpw
# Ed25519 vs RSA
#watchLater
https://www.youtube.com/watch?v=thfSHV7Q82k
