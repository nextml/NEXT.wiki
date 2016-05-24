
* Logging into a machine:

``` shell
cd NEXT/ec2
python next_ec2.py --key-pair=$KEY_PAIR --identity-file=$KEY_FILE docker_login amazon_machine_name

# amazon machine name from `python next_ec2.py ... launch amazon_machine_name`
# also viewable (with other stuff) on the AWS console
```

By default, the below will assume you are `docker_login`'d unless explicitly mentioned otherwise.

* To sync any changes you make locally on your machine to the remote ec2 machine, run the command `python next_ec2.py ... rsync amazon_machine_name`.
* We have a method to have your changes propagate instantly using the command line environment variable `CELERY_ON`. To use this, on the remote machine run `export CELERY_ON=False` (capitalization important) *before* running `docker-compose up`.
* You can also allow your changes to propagate using a slower method by running

``` shell
# remote machine
docker-compose stop # typically via cntrl-c
# docker-compose rm # pro: don't rerun experiment_*.script. con: not as safe.
docker-compose up
```

This allows the changes to propagate with all current experiments in place. You don't have to rerun your experiment script.

* When `docker_login`'d, NEXT prints out a lot of stuff, meaning it's hard to see debugging printing information. We have developed a `utils` function just for this and the usage is given below:

``` python
import next.utils as utils
utils.debug_print("This will be bold and yellow!")
```

#### TODO
This should cover: 
* disabling CELERY_ON (subject to debugging whatever issue Scott has been having with this)
* docker_login (maybe subject to packaging next_ec2.py and dependencies as an RPM or similar)
* utils documentation (specifically at least utils.debug_print)