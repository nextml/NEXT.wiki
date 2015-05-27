Given AWS credentials, within an hour of downloading our code, you can have a machine running on EC2 exactly replicating our experiments from the [NEXT paper](). The purpose of this guide is to describe the necessary steps to launch an adaptive learning experiment on NEXT, starting from scratch. If you’re new to AWS or EC2, you can begin by following the AWS account set-up guide [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html).

1. Clone the open-source NEXT repository using:

    ```
    $ git clone https://github.com/kgjamieson/NEXT.git
    ```
2. Navigate to our EC2 launch folder with:

    ```
    cd NEXT/ec2
    ```
3. Here you will find the next_ec2.py script. Using this script, you can:
    - launch a new cluster of any instance type
    - automagically install and run the NEXT docker modules
    - perform basic commands to start, stop, terminate, or login to your machines
    - sync local code changes to your machine
    - obtain the public URL for your machine
    - force immediate database backups
    - restore your database from s3

  This script is pretty simple to use. You can interact with all of it’s functions in the terminal with the following format:
