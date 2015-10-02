*Full details on can be found at [NEXT EC2 Launch Tutorial] or [NEXT EC2 Launch Quickstart]. This is only meant to be a guide used after you're familiar with those scripts. The [NEXT EC2 Launch Tutorial] covers all the same points this cheatsheet does more verbosely -- I would look there for more details on a particular bullet point.*

### Launch

[NEXT EC2 Launch Quickstart]:/nextml/NEXT/wiki/AWS-Account-Quickstart

* [Access keys] are required for the script to log in to Amazon's AWS
    * no IAM user: AWS > Identity and Access Management > Users > Add user > Download credentials
    * IAM user: AWS > IAM > Users > select username > User Actions > Manage Access Keys > Create Access Key > Download credentials
* Keypairs are required to access an EC2 machine
    * Keyfiles: AWS > EC2 > Key Pairs > Create key pair
    * ".pem" is not included for `--key-pair`
    * You have to change permissions on the keyfile. Look at the official Amazon docs, but `chmod 400 /path/to/key.pem` worked for me.

To launch the front end,

```shell
export AWS_ACCESS_KEY_ID=[key_id]
export AWS_SECRET_ACCESS_KEY=[secret]
export KEY_FILE=/path/to/key.pem
export KEY_PAIR=key
alias next_ec2='python next_ec2.py --key-pair=$KEY_PAIR --identity-file=$KEY_FILE '

next_ec2 createbucket [cluster-name]`
# copy and paste the `export` command the above command prints
next_ec2 launch [cluster-name]
```

[Access keys]:http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSGettingStartedGuide/AWSCredentials.html

### Launch script commands
*The full guide can be found at [NEXT EC2 Launch Tutorial]. Again, this cheatsheet is meant to be used after you're familiar with this. Further documentation can be found in the [startup script].*

[startup script]:/nextml/NEXT/blob/master/ec2/next_ec2.py
[NEXT EC2 Launch Tutorial]:/nextml/NEXT/wiki/NEXT-EC2-Launch-Tutorial

For ease, we will define `alias next_ec2='python next_ec2.py --key-pair=$KEY_PAIR --identity-file=$KEY_FILE '`

These commands should be run locally in the folder `NEXT/ec2/` because they're based of the file in that folder called `next_ec2.py`.

* `next_ec2 launch [cluster-name]` launches a cluster. This takes about 15 minutes to complete. This will start the web server and Amazon EC2 billing.
* `next_ec2 destroy [cluster-name]` destroys a cluster name. All data goes with it. This will stop the web server and EC2 billing.
* `next_ec2 stop [cluster-name]` stops a cluster and the billing associated. This will stop the web server and EC2 billing.
* `next_ec2 start [cluster-name]` starts a cluster that has previously been stopped. This will start the web server and EC2 billing.
* `next_ec2 get-master [cluster-name]` will print the public DNS of your EC2 instance. Your dashboard is visible at `http://<ec2-public-dns>:8000/dashboard/experiment_list` and the GUI frontend is visible at `http://<ec2-public-dns>`
* `next_ec2 --backup-filename=[backup-filename] backup [cluster-name]` forces a backup.
* `next_ec2 --backup-filename=[backup-filename] restore [cluster-name]` restores the backup onto cluster.
* `next_ec2 docker_login [cluster-name]` will log you into the remote machine.
* `next_ec2 rsync [cluster-name]` will rsync your local code up to your cluster. The server will propagate your changes and no restart is necessary.

### Docker commands
*There is further documentation that prints after you run the command `next_ec2 docker_login [cluster-name]`.*

These commands should be run on the remote machine EC2 instance.

* `docker-compose start` will start the server.
* `docker-compose stop` will stop the server.
* `docker-compose logs` and `docker-compose logs [tag]` will view all the logs and logs only relevant to `[tag]` respectively.
* `docker-compose ps` will list docker containers.


### Development workflow
*This is my personal development workflow.*

1. Make local changes.
2. Run `next_ec2 rsync [cluster-name]` locally to rsync your files up to the EC2 instance.
3. Play with the changes. The web server should propagate your changes automatically, but if you're running into trouble you can remotely run `docker-compose stop; docker-compose start`.
4. You can get error messages with `docker-compose logs` or `docker-compose logs [tag]`. This will help you go back to step 1 to make changes.

### Little notes
* Don't worry about stopping the command `next_ec2 launch [cluster-name]`. It will stop automatically when `docker-compose stop` is run.