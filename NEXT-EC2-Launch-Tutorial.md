Given AWS credentials, within an hour of downloading our code, you can have a machine running on EC2 exactly replicating our experiments from the [NEXT paper](). The purpose of this guide is to describe the necessary steps to launch an adaptive learning experiment on NEXT, starting from scratch. If you’re new to AWS or EC2, you can begin by following the AWS account set-up guide [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html).

## Quickstart

  This section aims to launch NEXT and replicate the NEXT experiments in as few commands as possible. For a more detailed introduction, the reader should continue on to the [next section](https://github.com/kgjamieson/NEXT/wiki/NEXT-EC2-Launch-Tutorial#launching-next-on-ec2) of this tutorial.

  Export AWS credentials (i.e. set environmental variables), Git the code (download the latest version of the code), launch a new EC2 instance in the cloud, and run NEXT. Begin by opening up a terminal and executing the following commands:

  ```
  $ export AWS_SECRET_ACCESS_KEY = your_secret_aws_access_key_here
  $ export AWS_ACCESS_KEY_ID = your_aws_access_key_id_here
  $ git clone https://github.com/kgjamieson/NEXT.git
  $ sudo pip install boto
  $ cd NEXT/ec2
  $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> \
    launch <cluster-name>
  ```

  To replicate the NEXT experiments, export your public DNS, run the examples script, and rsync the code to EC2:

  ```
  $ python NEXT/ec2/next_ec2.py --key-pair=<keypair> --identity-file=<key-file> \
    get-master <cluster-name>
  $ export NEXT_FRONTEND_BASE_GLOBAL_HOST=your_public_ec2_DNS_here
  $ export NEXT_FRONTEND_BASE_GLOBAL_PORT=8001
  $ python NEXT/examples/run_examples.py
  ```

  The replica experiment dashboards should now be running on:

  ```
  http://your_public_ec2_DNS_here:8000/dashboard/experiment_list
  ```
  And experiment query pages accessible at:

  ```
  http://your_public_ec2_DNS_here:8000/query/query_page/<app_id>/<exp_uid>/<exp_key>
  ```

## Launching NEXT on EC2

1. We’ll begin by setting our AWS secret access key and access key ID as environment variables using:

    ```
    $ export AWS_SECRET_ACCESS_KEY = your_secret_aws_access_key_here
    $ export AWS_ACCESS_KEY_ID = your_aws_access_key_id_here
    ```

2. Clone the open-source NEXT repository using:

    ```
    $ git clone https://github.com/kgjamieson/NEXT.git
    ```
  ![Imgur](http://i.imgur.com/DQq4uUs.png)

3. Navigate to our EC2 launch folder with:

    ```
    $ cd NEXT/ec2
    ```

5. Now we can fire up the NEXT system using the `<launch>` command. This command will create a new EC2 instance, pull the NEXT repository to that instance, install all of the relevant Docker images, and finally run all Docker containers:
    ```
    $ sudo pip install boto
    $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> launch <cluster-name>
    ```

  For example, if you would like to fire up a c3.8xlarge instance type, after filling in your credentials, your launch command will look something like this:

  ```
  $ python next_ec2.py --key-pair=my_aws_key --identity-file=~/Downloads/my_aws_key.pem \
  --instance-type=c3.8xlarge launch next_test_instance
  ```
  ![Imgur](http://i.imgur.com/HlkMp4R.png)

  The previous command will take a few minutes to run. In addition `<launch>`, next_ec2.py can perform many `<actions>` including:
    - `<launch>`: launch a new cluster of any instance type
    - `<docker_up>`: automagically build and run the NEXT docker modules
    - perform basic EC2 operations like `<start>`, `<stop>`, `<login>`, or terminate using `<destroy>`
    - `<rsync>`: sync local code changes to your machine
    - `<get-master>`: obtain the public DNS and URL for your machine
    - `<backup>`: force immediate database backups
    - `<restore>`: restore your database from s3

  This script is pretty simple to use. You can interact with all of these functions in the terminal with the following format:
  ```
  $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> <action> <cluster-name>
  ```
  where:
    - `<keypair>` is the name of your EC2 key pair
    - `<key-file>` is the private key file for your key pair
    - `<action>` is what you want to do (e.g. launch, stop, dockerup, rsync, destroy)
    - `<cluster-name>` is the name to give to your cluster

## Simulating Experiments on NEXT

6. Once your terminal shows a stream of many multi-colored docker appliances, you are now running the NEXT system. Obtain the public-DNS of your new instance and other relevant AWS info, use the following command:

    ```
    $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> get-master <cluster-name>
    ```
  ![Imgur](http://i.imgur.com/399tEht.png)

7. Using the public-DNS from the previous step, we can now navigate to the NEXT system experiment page:
  ```
  http://your_public_ec2_DNS_here:8000/dashboard/experiment_list
  ```

  Here you can view lots of information about past and current experiments, including learning curves, response times, query counts, and many other important metrics.
  ![Imgur](http://i.imgur.com/rJiNley.png)

8. Since you're launching the NEXT system for the first time, you don’t have any experiments yet! To give you a taste of how these run, we have provided a testing script that simulates each type of experiment variety from the NEXT paper. Let’s navigate into that testing directory:

    ```
    $ cd next-discovery/next_frontend_base/next_frontend_base/controllers/tests
    ```

  This testing script utilizes the NEXT system RESTful API, so you can run it on your local computer and see your query responses coming into your EC2 instance. This script looks for the public-DNS and port for this API, so we’ll need to set those environment variables locally before we run:

  ```
  $ export NEXT_FRONTEND_BASE_GLOBAL_HOST=your_public_ec2_DNS_here
  $ export NEXT_FRONTEND_BASE_GLOBAL_PORT=8001
  ```
  Finally, you can go ahead and run this script to visualize some results:

  ```
  $ python run_all_tests.py
  ```

  ![Imgur](http://i.imgur.com/2tjkLOv.png)

9. You will now see lots of data streaming in your terminal. This script goes through the process of initializing an experiment in NEXT, and then providing that experiment with thousands of queries and responses. We can navigate back to our experiment dashboard to view this:
  ```
  http://your_public_ec2_DNS_here:8000/dashboard/experiment_list
  ```

  ![Imgur](http://i.imgur.com/oTJ01ny.png)

  Click on an Experiment ID to view the experiment graphs and metrics:

  ![Imgur](http://i.imgur.com/PJrt9x2.png)

## Instance teardown and database backups

10. And *wallah!* You have simulated your first active learning experiments on the NEXT system. The rest of this tutorial is optional, but covers key topics including:
  - stopping and restarting your EC2 machine for later
  - immediate data backups to S3
  - terminating your EC2 machine
  - database recovery from S3
  - rsyncing local code changes to your EC2 machine.

11. If you desire to stop your EC2 machine so you can bring it back later, you can use the following command in the usual format:

  ```
  $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> stop <cluster-name>
  ```
  and to restart that same instance and launch the NEXT system:
  ```
  $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> start <cluster-name>
  ```
12. If you desire instead to terminate your machine, you can save all of the database records for future use by doing a database backup to AWS S3:

  ```
  $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> --backup-filename=<backup-filename> backup <cluster-name>
  ```

  For example, your command should look like the following:
  ```
  $ python next_ec2.py --key-pair=my_aws_key --identity-file=~/Downloads/my_aws_key.pem \
  --backup-filename=next_tutorial_backup_db backup next_test_instance
  ```
  Once completed, you can safely terminate your EC2 instance using:
  ```
  $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> destroy <cluster-name>
  ```

13. When it comes time to access the data you backed up, you can fire up a new EC2 instance and launch the NEXT system using, again, the following command:

    ```
    $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> launch <cluster-name>
    ```
  After a few minutes, when the system is back online, you can verify that this is a fresh NEXT installation, navigate to the experiment dashboard and see that it does not reflect our past simulations:
	```
  http://your_public_ec2_DNS_here:8000/dashboard/experiment_list
  ```
  You can restore your database with the contents of your previous backup using:
  ```
  $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> --backup-filename=<backup-filename> restore <cluster-name>
  ```
  Using our previous backup example, the command is:
  ```
  $ python next_ec2.py --key-pair=my_aws_key --identity-file=~/Downloads/my_aws_key.pem \
  --backup-filename=next_tutorial_backup_db.tar.gz restore <cluster-name>
  ```
  where `<cluster-name>` is the name of your recently launched instance.

14. And *wallah* once again! Navigate back to our experiment dashboard to see that all of your backed up experiments are available:
  ```
  http://your_public_ec2_DNS_here:8000/dashboard/experiment_list
  ```

## Updating the code and conclusion

15. Finally, if you are interested in changing the code (and we hope you are), whether that means adding your own algorithm, running a custom experiment, or even helping us build out our testing framework, we want it to be easy to iteratively change code. To accomplish this aim, most of us develop on our local computers using a text editor like EMACS or Sublime Text. After we are happy with our changes and want to test them out on our running NEXT system in EC2, we use the following rsync command:
  ```
  $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> rsync <cluster-name>
  ```
  This command hot-swaps out the NEXT repository currently in use in /usr/local on EC2 with the one you have been working on locally, and all changes should immediately be reflected in your running NEXT system without a restart.

  ![Imgur](http://i.imgur.com/BK0Y0At.png)

16. This concludes the NEXT EC2 launch tutorial. We would love to hear feedback about your experience, so please contact us on GitHub via the issue tracker with any comments or questions you have! The next NEXT tutorial goes more in depth into the process to run your own experiments, starting from configuring and running a custom experiment, all the way to distributable query page URLs that can be used to adaptively collect data from anyone with the link.