While looking at the below troubleshooting hints, look at the output
your script gives you, towards the end. The keywords you're looking for
will probably be in the last couple lines.

#### `InvalidKeyPair.NotFound` error while trying to launch my cluster

Keypairs and AMIs are specific to a region. Changing the default region or passing in the `--ami` and `region` flags for the region you created the keypair in should work.

*Solution*: Assuming that your key-pair and key-file are indeed correct, the error is most likely cause by a mismatch in region. The AWS EC2 keys are only in one region and are not global and the `next_ec2.py` script uses the default region `us-west-2`. 

There are two solutions

1. Change your AWS region to Oregon and create a key pair there. The image below
shows how.

![oregon](https://cloud.githubusercontent.com/assets/1320475/10227640/13e79014-6834-11e5-8531-808a98f76b94.png)

This is documented on GitHub with [NEXT issue
\#11](https://github.com/nextml/NEXT/issues/11).

2. Specify a region using `--region=`. If you do this, you must also specify an AMI. We recommend an Ubuntu backed AMI, you can use the official Ubuntu [guide](http://cloud-images.ubuntu.com/locator/ec2/) to help you choose a volume.

#### I get errors with Python's `print` statement

Errors such as `SyntaxError: Missing parentheses in call to 'print'`

This is happening because Python 3 is being used using to run a python script. This issue can be avoided by running it under a Python 2 interpreter. This change *should* be local or it *could* (but should not be!) system-wide.

*Solution*: Activate a
[virtualenv](http://virtualenv.readthedocs.org/en/latest/) for Python 2
(I would go with Python 2.7).

To do that, you can either use `virtualenv` or `conda` (but only if you
use the [Anaconda](https://store.continuum.io/cshop/anaconda/) Python
distro.

```shell
# if using Anaconda. Can be run from anywhere
create --name py26 python=2.6 anaconda

# setup if using virtual env
mkdir env      # making the environment folder
virtualenv env # activating the virtualenv

# virtualenv activation. Must have the path to `activate`
source env/bin/activate

# get rid of virtualenv (applies to both conda and virtualenv)
source deactivate
```

Python 3 is not backwards compatible with Python 2, and our project uses Python 2. If this error happens, it's almost certainly because you're using Python 3 by default.