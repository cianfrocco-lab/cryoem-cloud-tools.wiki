## Users:
Each user needs to have the appropriate permissions & keypair created for them.
* Keypair
* Access ID & Secret ID
* Access to EC2 & S3: IAM=AmazonEC2FullAccess & AmazonS3FullAccess

In the home directory of the user, create a directory: 
<pre>/home/[user]/.aws/</pre>

Into this directory, place aws_init.sh. 

Edit aws_init.sh to include: 
* Absolute path to key pair
* Access & secret ID
* path to AWS code directory
* research group name
