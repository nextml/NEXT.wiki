Given AWS credentials, within an hour of downloading our code, you can have a machine running on EC2 exactly replicating our experiments from the [NEXT paper](http://www.cs.berkeley.edu/~kjamieson/resources/next.pdf). The purpose of this guide is to describe the necessary steps to launch an adaptive learning experiment on NEXT, starting from scratch. If you’re new to AWS or EC2, you can begin by following our AWS account quickstart [here](https://github.com/nextml/NEXT/wiki/AWS-Account-Quickstart) or the more in-depth official AWS account set-up guide [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html).

## Launching NEXT on EC2

1. We’ll begin by setting our AWS secret access key and access key ID as environment variables using:

    ```
    $ export AWS_SECRET_ACCESS_KEY = [your_secret_aws_access_key_here]
    $ export AWS_ACCESS_KEY_ID = [your_aws_access_key_id_here]
    ```

2. Clone the open-source NEXT repository using:

    ```
    $ git clone https://github.com/nextml/NEXT.git
    ```
  ![Imgur](http://i.imgur.com/DQq4uUs.png)

3. Navigate to our EC2 launch folder with:

    ```
    $ cd NEXT
    $ sudo pip install -r local_requirements.txt
    ```

4. For persistent data storage, we first need to create a bucket in AWS S3 using `createbucket`:
   ```
   $ cd ec2
   $ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] createbucket [cluster-name]
   ```
   where:
      - `[keypair]` is the name of your EC2 key pair
      - `[key-file]` is the private key file for your key pair
      - `[cluster-name]` is the custom name you create and assign to your cluster

   This will print out another environment variable command:
   ```
   export AWS_BUCKET_NAME=[bucket_uid]
   ```
   Copy and paste this command into your terminal. 

5. Now we can fire up the NEXT system using the `launch` command. This command will create a new EC2 instance, pull the NEXT repository to that instance, install all of the relevant Docker images, and finally run all Docker containers:
    ```
    $ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] launch [cluster-name]
    ```

  For example, if you would like to fire up a c3.8xlarge instance type, after filling in your credentials, your launch command will look something like this:

  ```
  $ python next_ec2.py --key-pair=my_aws_key --identity-file=/home/username/Downloads/my_aws_key.pem \
  --instance-type=c3.8xlarge launch next_test_instance
  ```
  ![Imgur](http://i.imgur.com/HlkMp4R.png)

  The previous command will take a few minutes to run. In addition `launch`, next_ec2.py can perform many `[actions]` including:
    - `launch`: launch a new cluster of any instance type
    - `docker_up`: automagically build and run the NEXT docker modules
    - perform basic EC2 operations like `start`, `stop`, `login`, or terminate using `destroy`
    - `rsync`: sync local code changes to your machine
    - `get-master`: obtain the public DNS and URL for your machine
    - `backup`: force immediate database backups
    - `restore`: restore your database from s3

  This script is pretty simple to use. You can interact with all of these functions in the terminal with the following format:
  ```
  $ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] [action] [cluster-name]
  ```

## Replicating Experiments on NEXT

The next [NEXT tutorial demonstrates how to replicate the experiments](https://github.com/kgjamieson/NEXT/wiki/Replicating-NEXT-Experiments) from the NEXT paper which will help you get your feet wet in starting experiments. It will be easy to modify experiments for your own purposes. If you wish to add your own algorithms or applications, take a look at our [Developer's guide](https://github.com/kgjamieson/NEXT/wiki/NEXT-Developer-Guide)

## Instance teardown and database backups

6. You have simulated your first active learning experiments on the NEXT system. The rest of this tutorial is optional, but covers key topics including:
  - stopping and restarting your EC2 machine for later
  - immediate data backups to S3
  - terminating your EC2 machine
  - database recovery from S3
  - rsyncing local code changes to your EC2 machine.

7. If you desire to stop your EC2 machine so you can bring it back later, you can use the following command in the usual format:

  ```
  $ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] stop [cluster-name]
  ```
  and to restart that same instance and launch the NEXT system:
  ```
  $ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] start [cluster-name]
  ```
8. If you desire instead to terminate your machine, you can save all of the database records for future use by doing a database backup to AWS S3:

  ```
  $ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] --backup-filename=[backup-filename] backup [cluster-name]
  ```

  For example, your command should look like the following:
  ```
  $ python next_ec2.py --key-pair=my_aws_key --identity-file=/home/username/Downloads/my_aws_key.pem \
  --backup-filename=next_tutorial_backup_db backup next_test_instance
  ```
  Once completed, you can safely terminate your EC2 instance using:
  ```
  $ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] destroy [cluster-name]
  ```

9. When it comes time to access the data you backed up, you can fire up a new EC2 instance and launch the NEXT system using, again, the following command:

    ```
    $ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] launch [cluster-name]
    ```
  After a few minutes, when the system is back online, you can verify that this is a fresh NEXT installation, navigate to the experiment dashboard and see that it does not reflect our past simulations:
  ```
  http://your_public_ec2_DNS_here:8000/dashboard/experiment_list
  ```
  You can restore your database with the contents of your previous backup using:
  ```
  $ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] --backup-filename=[backup-filename] restore [cluster-name]
  ```
  Using our previous backup example, the command is:
  ```
  $ python next_ec2.py --key-pair=my_aws_key --identity-file=/home/username/Downloads/my_aws_key.pem \
  --backup-filename=next_tutorial_backup_db.tar.gz restore [cluster-name]
  ```
  where `[cluster-name]` is the name of your recently launched instance.

10. Navigate back to our experiment dashboard to see that all of your backed up experiments are available:
  ```
  http://your_public_ec2_DNS_here:8000/dashboard/experiment_list
  ```