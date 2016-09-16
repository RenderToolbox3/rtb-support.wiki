Here are some instructions for how to mount an S3 bucket on an OS X workstation.  This should be a good way to access renderings and other results from jobs that we run on AWS.

When it works, the S3 bucket will look like it's part of the local file system.  You'll be able to browse the files and open them in the Finder or Matlab.  The data will only be transferred when you actually open a file, so it's OK if you can't fit the whole bucket on your local drive.

# Install Python and the AWS Command Line Interface
You'll need the [AWS Command Line Interface](http://docs.aws.amazon.com/cli/latest/userguide/installing.html#install-with-pip).  If you have [pip](https://en.wikipedia.org/wiki/Pip_(package_manager)) installed, then it should be easy:
```
sudo pip install awscli
```

OS X comes with Python, but on my El Capitan install pip was missing.  So I used [Homebrew](http://brew.sh/) to install a regular version of Python that comes with pip:
```
brew install python
```

Then the pip command worked as above.

# Install Python and the AWS Command Line Interface
You also need to configure the AWS Command Line Interface to work with our AWS account:
```
aws configure
AWS Access Key ID: ??? 
AWS Secret Access Key: ??? 
Default region name: us-east-1 
Default output format: json
```

It will prompt you for some information.  The first two you can find in the credentials file I sent separately.  The default region should be `us-east-1`, and the default output format should be `json`.

# Install osxfuse
You need to have [osxfuse](https://osxfuse.github.io/) installed.  This allows you to mount things on the local file system, without getting involved with the kernel.

Go to the [releases page](https://github.com/osxfuse/osxfuse/releases), download the .dmg, and run the installer.

# Install yas3fs
Now you can install "Yet Another S3 File System", aka [yas3fs](https://github.com/danilop/yas3fs).  It should be easy with pip:
```
sudo pip install yas3fs
```

# Mount an S3 Bucket
Finally, you should be able to mount an S3 bucket.  In this case, the name of the bucket is `render-toolbox-test` and it will be mounted at `~/Desktop/render-toolbox-test`.  You can change either value as needed.
```
yas3fs s3://render-toolbox-test ~/Desktop/render-toolbox-test --mkdir
```

You should see the volume in the Finder, and you should be able to browse and open files.

When done, you can unmount the bucket:
```
umount  ~/Desktop/render-toolbox-test
rmdir ~/Desktop/render-toolbox-test
```