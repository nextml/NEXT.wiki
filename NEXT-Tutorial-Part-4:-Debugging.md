#### Little tips
* after you `docker_login` to your machine, you can view the changes to your code by running

``` shell
docker-compose stop # typically via cntrl-c
# docker-compose rm # pro: don't rerun experiment_*.script. con: not as safe.
docker-compose up
```

This allows the changes to propagate with all current experiments in place. You don't have to rerun your experiment script.

#### TODO
This should cover: 
* disabling CELERY_ON (subject to debugging whatever issue Scott has been having with this)
* docker_login (maybe subject to packaging next_ec2.py and dependencies as an RPM or similar)
* utils documentation (specifically at least utils.debug_print)