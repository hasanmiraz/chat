- See the Amazon tool for cloud compute: [[Amazon Electric Compute Cloud (EC2)]]
# Creating a Bucket
https://www.youtube.com/watch?v=mDRoyPFJvlU
<iframe width="560" height="315" src="https://www.youtube.com/embed/mDRoyPFJvlU?si=3ZdOqz04FbbwDKA3" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
- Easy to scale
- Accessible from anywhere
- Inexpensive
- Bucket Versioning will increase costs
- You should not give public access - there have been some high profile hacking incidents because the bucket was public
	- If you do not make it public, clicking the object URL will result in "Access Denied"
- Folders are not real folders - the file system is flat
- Buckets need to be emptied before they are deleted
# Sharing files using presigned URLs
https://www.youtube.com/watch?v=DVc9VRt-7IQ
<iframe width="560" height="315" src="https://www.youtube.com/embed/DVc9VRt-7IQ?si=RekWcmVLvLCO3Nyy" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
- eg. if you are a property manager and you need your tenants to download your lease agreement.
- Just sharing the Object URL won't work because public access is blocked
- Click the "share with a presigned URL" button
	- you select how long you want it to be valid for
	- it will automatically copy to your clipboard
- There is a software developer kit (SDK) to use this in an app programatically
	- Amazon documentation https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html has SDKs
	- `boto3` is the python SDK

![](https://i.imgur.com/c5G8R1g.png)
- example of a python script that uses `boto3` to generate a presigned URL
- there are several ways to handle credentials when you are using `boto3`: https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html