The purpose of this quickstart is to clearly outline the steps involved in creating an AWS account from scratch, and obtaining the all of the account information and secure access keys necessary for launching NEXT. AWS provides their own getting started guide, so users should refer [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html) for a more in-depth introduction to AWS as desired.

### Create an account

1. Go to `http://aws.amazon.com/` and click Sign Up.

2. Follow the on-screen instructions until you are logged into the AWS console.

### Create an access key

1. Go to the Security Credentials in the dropdown under your name.

2. Click on the Access Keys (Access Key ID and Secret Access Key) tab.

3. Click the create new access key button. In the corresponding pop-up, click show access keys. Write your Access Key ID and Secret Access Key down or save them to a secure location for later reference.

### Create a key pair

1. Go to the AWS EC2 console. 

2. Click on Security Groups in the left navbar.

3. Click Create Key Pair and download your private `.pem` key file. Then use the following command to set the permissions of your private key file so that only you can read it:
   ```
   $ chmod 400 [my_private_key_name].pem
   ```

### Test it out

