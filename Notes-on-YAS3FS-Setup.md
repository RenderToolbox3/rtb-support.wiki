This is an informal notes page. I am using it to keep track of configuration steps while I work towards scheduling and running big RenderToolbox3 jobs on AWS.

# S3 Bucket and File System Config.
One thing we need for scheduling and running big jobs is a persistent place to store input and output files.

We can use S3 for this.  We can mount an S3 bucket as part of the file system using [yas3fs](https://github.com/danilop/yas3fs).  Since S3 works by REST, the file system operations can be a little slow.  Especially for lots of small files.  But the functionality seems to be there.

In addition, we can set up yas3fs as a "cluster" file system, allowing multiple clients to connect and see updates made by each other.  So compute nodes and workstations can share the bucket.

## Instructions
I followed the instructions in the official [README](https://github.com/danilop/yas3fs/blob/master/README.md) and [wiki](https://github.com/danilop/yas3fs/wiki/mini-How-to-create-a-yas3fs-%22cluster%22-on-Amazon-Linux).  

These instructions mostly worked.  I hit a few small bumps, but found enough help in the [Issues](https://github.com/danilop/yas3fs/issues) to get things working on AWS, my iMac, and my Linux notebook.

## AWS Config.
I had to set up a few things throughout our AWS account.

I am using istances with our IAM Role called `ecsInstanceRole`.  This has access to policies for S3 access and communicating by message queues:
 - `AmazonSQSFullAccess`
 - `AmazonSNSFullAccess`
 - `AmazonS3FullAccess`

I created a "Topic" to use for messaging between clients that want to access the "cluster" file system:
 - Go to SNS console, create a "Topic".
 - Open the topic for everyone
 - Remember the ARN for this topic.  Mine happened to be `arn:aws:sns:us-east-1:547825153113:render-toolbox-working-topic`

Go to S3 console, create a bucket to share:
 - Open the bucket for Registered AWS users
 - Remember the bucket url.  Mine happened to be `s3://render-toolbox-working`

## iMac config.
The following let me mount and unmount the bucket on my iMac:
```
install [osxfuse](https://github.com/osxfuse/osxfuse/releases)
sudo pip install --ignore-installed yas3fs

mkdir -p ~/Desktop/render-toolbox-working
yas3fs s3://render-toolbox-working ~/Desktop/render-toolbox-working --topic arn:aws:sns:us-east-1:547825153113:render-toolbox-working-topic --new-queue

umount ~/Desktop/render-toolbox-working/
```

I'm not sure why `--ignore-installed` was necessary, but it got it working.

## Linux Mint config.
The following let me mount and unmount the bucket on my Linux Mint/Ubuntu notebook:
```
sudo apt-get -y install fuse python-pip 
sudo pip install yas3fs
sudo sed -i'' 's/^# *user_allow_other/user_allow_other/' /etc/fuse.conf
sudo chmod a+r /etc/fuse.conf

export AWS_ACCESS_KEY_ID=???
export AWS_SECRET_ACCESS_KEY=???

mkdir ~/Desktop/render-toolbox-working
yas3fs s3://render-toolbox-working /home/ben/Desktop/render-toolbox-working --topic arn:aws:sns:us-east-1:547825153113:render-toolbox-working-topic --new-queue --recheck-s3

fusermount -u ~/Desktop/render-toolbox-working
```

I'm not sure why I had to explicitly export my AWS credentials, but this got it working.  Likewise, I'm not sure why we need the `--recheck-s3` flag, but this made it go.

## AWS Instance Config.
The following let me mount and unmount the bucket on an AWS Ubuntu instance:

Assign `ecsInstanceRole` for instance, as described above.

```
sudo apt-get update
sudo apt-get -y install fuse python-pip 
sudo pip install yas3fs
sudo sed -i'' 's/^# *user_allow_other/user_allow_other/' /etc/fuse.conf
sudo chmod a+r /etc/fuse.conf

mkdir ~/render-toolbox-working
yas3fs s3://render-toolbox-working ~/render-toolbox-working --topic arn:aws:sns:us-east-1:547825153113:render-toolbox-working-topic --new-queue

fusermount -u ~/render-toolbox-working
```

## AWS Instance Startup Mount
The following let me automatically mount the bucket at AWS instance startup time.  This allowed me to save and AMI for the instance, and cause the bucket to be mounted automatically for all instances launched from that AMI.

`$ cat /etc/rc.local`
```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# mount our S3 bucket for render toolbox stuff
su -c "yas3fs s3://render-toolbox-working ~/render-toolbox-working --topic arn:aws:sns:us-east-1:547825153113:render-toolbox-working-topic --new-queue" - ubuntu

exit 0

```

This is cool and handy.  However, it hard-codes the config. for one particular bucket, which might not be what we want.  It might be better to do the mount at job scheduling time, which would let us choose the bucket and config suited for a particular job.