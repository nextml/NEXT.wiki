# Developer Guide

## What this guide covers
This guide is intended to prepare someone to develop on NEXT. The guide is broken into three big pieces which build on each other:
- Add a new algorithm for an existing application (e.g. adding 'UncertaintySampling' algorithm to 'BinaryClassification' application)
- Add a new application (e.g. adding a 'MulticlassClassification')
- Modify NEXT's internal systems (e.g. improve job sheduling or adding additional functionality)
The following assumes that you have cloned the NEXT repository and is located in a folder NEXT. 

## Suggested work flow for developing on NEXT

It will be useful to discuss a work flow that has proved useful in developing on NEXT. This guide assumes that you are using an AWS EC2 server to host NEXT and the appropriate access keys and bucket have already been setup and set as environment variables (see ?). 

### Launching NEXT

Open a terminal on your local machine that has a copy of the NEXT repository and navigate to `NEXT/ec2/`. Now execute

```
$ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] --instance-type=[instance-type] launch [cluster-name]
```

where:
- `[keypair]` is the name of your EC2 key pair
- `[key-file]` is the private key file for your key pair
- `[instance-type]` is the type of instance to start on EC2 (e.g. c3.8xlarge)
- `[cluster-name]` is the custom name you create and assign to your cluster (e.g. next_dev)

NEXT is built on Docker and takes advantage of Docker-Compose to orchestrate all the components of NEXT. 

```
NEXT 
└───local
└───examples
└───ec2
|   ├───templates
|   │   │   docker-compose.yml
|   │   │   docker_login.sh
|   │   │   docker_up.sh
|   │   │   setup.sh
|   │   next_ec2.py
└───next
```

When executed, `next_ec2.py`:
1. launches a new machine of the specified instance-type on AWS EC2 with an Ubuntu image,
2. rsyncs (uploads) all the code in the NEXT folder up to the EC2 server at location `/usr/local/next-discovery`
3. fills in all the templates according to your specific instance of NEXT and rsyncs them to the root directory of NEXT, `/usr/local/next-discovery`,
4. remotely executes `setup.sh` on the machine which installs Docker and other minimal dependencies, 
5. remotely executes `docker_up.sh` which builds all the Docker containers and brings the server up.    

When the server is running you will see streaming colored text that is the logs of the running containers. On your keyboard hit `CTRL +  C` a few times to stop the containers and drop you to the prompt on your local machine. 

### Using docker_login

Now execute the command

```
$ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] docker_up [cluster-name]
```

which will drop you inside a terminal on the remote ec2 machine. The significance of using this shortcut to login to the machine (instead of just using SSH) is that Docker and the NEXT system relies on environmental variables that are automatically set by the scripts for you. When you connect to the machine, you will see the following dialog:

```
 Docker Environmental Variables Successfully Set

 Useful Docker Commands:
    'docker-compose ps' : inspect Docker containers

    'docker-compose up' : launch NEXT (append ' -d' to run containers in the background)

    'docker-compose stop' : stop containers without losing data to change code

    'docker rm -fv $(docker ps -a -q)' : irrecovably delete all containers and their data

    'docker rmi -f $(docker images -a -q)' : delete all docker images ('docker-compose build' to rebuild)

    'docker-compose logs' : live stream logs from all containers (use 'docker-compose logs [container_name]' to see single container's logs where [container_name] is the name of the container in the docker-compose.yml file)

 Tip: Getting strange errors when trying 'docker-compose up' AND you don't care about losing data? Remove the containers and try again.
 ```

 These few commands describe most things you'd want to do to develop or debug. If you enjoy running in a clean environment and don't care about losing data (i.e. during testing or developing) then you can remove the containers with  `docker rm -fv $(docker ps -a -q)` and then start NEXT back up with `docker-compose up`. Alternatively, you could execute `docker-compose up -d` to run NEXT in the background and you could check the health of the containers by executing `docker-compose ps`. If you want to inspect the database or debug code within a particular container, docker-compose allows you the functionality to do that, see their website for documentation. 

### Three terminals and a browser

*Terminal 1* Open a local terminal in `NEXT/ec2` and `docker_login` into your machine. Execute `docker-compose up` to get the server up and running.

*Terminal 2* Open a local terminal in `NEXT/ec2` and execute the command

```
$ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] get-master [cluster-name]
```

and record the ``public_dns_name`` which we will denote as `[public_dns_name]`. 

*Terminal 3* Open a local terminal in `NEXT/next/api/tests` and set the environment variable:

```
$ export NEXT_BACKEND_GLOBAL_HOST=[public_dns_name]
```
followed by executing
```
$ python test_api_cardinal_multiprocessing.py
```
which will create a new experiment of app-type `CardinalBanditsPureExploration` with a number of algorithms and start simulating many simultaneous users interacting with the server. While this script is executing, open a web-browser and navigate to `[public_dns_name]:8000/dashboard/experiment_list`. You should see an experiment listed there, click on it to see its dashboard. This dashboard gives all sorts of timing information useful for tuning algorithm performance as well as API end points allowing you to download all participant data or view any exceptions that happened while executing this experiment, a crucial component in debugging your code. Inspecting the Docker logs in *Terminal 1* is also useful for diagnosing bugs.


#### Executable code changes only  
Suppose you're adding an algorithm or modifying existing code in the code-base. That is, you are not requiring the installation of additional software in the containers, you are simply changing the way the code is being executed in the containers. Assume you've made some changes to the local code in `/NEXT` or its subfolders. 

*Terminal 1* Stop the running containers (hitting `CTRL + C` to kill them is okay). If you don't care about losing data as in during testing or debugging, it is recommended to remove the containers between restarts with the command `docker rm -fv $(docker ps -a -q)`.

*Terminal 2* To rsync all code in `/NEXT` to the server, execute the command

```
$ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] rsync [cluster-name]
```

and note that the latest `docker-compose.yml` file that was uploaded and will be used is displayed (sometimes useful for debugging). 

*Terminal 1* Execute `docker-compose up` to start NEXT. 

*Terminal 3* Execute the test script
```
$ python test_api_cardinal_multiprocessing.py
```

*Browser* Navigate to `[public_dns_name]:8000/dashboard/experiment_list` and see the experiment dashboard.
 
#### Installed software changes

When `docker-compose up` is run for the very first time, it builds images of all the containers which among other things includes installing all the necessary software packages specified by the Docker image (see `NEXT/next/base_docker_image/Dockerfile`). If additional software or packages need to be installed for your changes to run, they must be added to this Dockerfile. But we cannot simply remove the containers and `docker-compose up` because Docker will reuse the previously built images that do not contain this new software. It is necessary that you not only remove the containers but also remove the images using  `docker rmi -f $(docker images -a -q)`. After this is done, when `docker-compose up` is executed the Docker images will all be rebuilt from scratch. This is somewhat wasteful as we likely only need to rebuild just one container that requires the additional software. In addition, you could also have logged into the individual container and simply installed the software there (this is the preferred solution if you do not want to lose data or mess with backing up and restoring the database) but this is beyond the scope of this document. 


## Adding a new algorithm to an existing application
One of the goals of NEXT is to encourage experimentation by making it easy to write and compare active learning algorithms. Let's assume that we have an implemented learning application called `CardinalBanditsPureExploration` but only a `RandomSampling` algorithm, and we would like to add a new algorithm called `SimpleUCB` to NEXT. 

### Create algorithm script
Create two Python scripts, `__init__.py` and `SimpleUCB.py`, and put these in a new folder named `SimpleUCB` at location `NEXT/next/apps/CardinalBanditsPureExploration/algs`. It is necessary that the script name and the folder name match. Let `__init__.py` be a one line script matching
```
from .SimpleUCB.py import *
```
We will fill in `SimpleUCB.py` next. Your file structure should now look like this (assume that a `RandomSamping` algorithm already exists):

```
NEXT 
└───local
└───examples
└───ec2
└───next
    ├───api
    ├───apps
    |   └───CardinalBanditsPureExploration
    |   |   └───algs
    |   |   |   └───RandomSampling
    |   |   |   └───SimpleUCB
    |   |   |   |   |   SimpleUCB.py
    |   |   |   |   |   __init__.py
    |   |   └───widgets
    |   |   └───dashboard
    |   |   |   CardinalBanditsPureExploration.py
    |   |   |   Info.py
    |   |   |   Prototype.py
	|   └─── ...
    ├───base_docker_image
    ├───broker
    ├───dashboard
    ├───query_page
    ├───database
    ├───database_client
    ├───logging_client
    ├───resource_client
    ├───utils
    │   constants.py
    │   __init__.py
```

### Implement the Prototype
Any new algorithm must implement the interface defined in `Protoype.py` in the app folder. For `CardinalBanditsPureExploration` we have `Prototype.py`: 
```python
class CardinalBanditsPureExplorationPrototype(object):
  def __init__(self): 
    self.app_id = 'CardinalBanditsPureExploration'

  def initExp(self,resource,n,R,failure_probability):
    """
    initialize the experiment 

    Expected input:
      (next.resource_client.ResourceClient) resource : resource client, can cell resource.set(key,value), value=resource.get(key) 
      (int) n : number of arms
      (float) R : sub-Gaussian parameter, e.g. E[exp(t*X)]<=exp(t^2 R^2/2), defaults to R=0.5 (satisfies X \in [0,1])
      (float) failure_probability : confidence

    Expected output (comma separated):
      (boolean) didSucceed : did everything execute correctly
    """
    return NotImplementedError

  def getQuery(self,resource,do_not_ask_list):
    """
    A request to ask which index/arm to pull

    Expected input:
      (next.resource_client.ResourceClient) resource : resource client, can cell resource.set(key,value), value=resource.get(key) 
      (list of int) do_not_ask_list : indices in {0,...,n-1} that the algorithm must not return. If there does not exist an index that is not in do_not_ask_list then any index is acceptable (this changes for each participant so they are not asked the same question twice)


    Expected output (comma separated): 
      (int) target_index : idnex of arm to pull (in 0,n-1)
    """
    return NotImplementedError
  
  def processAnswer(self,resource,target_index,target_reward):
    """
    reporting back the reward of pulling the arm suggested by getQuery

    Expected input:
      (next.resource_client.ResourceClient) resource : resource client, can cell resource.set(key,value), value=resource.get(key) 
      (int) target_index : index of arm pulled
      (int) target_reward : reward of arm pulled

    Expected output (comma separated): 
      (boolean) didSucceed : did everything execute correctly
    """
    return NotImplementedError

  def predict(self,resource):
    """
    uses current model to return empirical estimates with uncertainties

    Expected input:
      (next.resource_client.ResourceClient) resource : resource client, can cell resource.set(key,value), value=resource.get(key) 

    Expected output: 
      (list float) mu : list of floats representing the emprirical means
      (list float) prec : list of floats representing the precision values (standard deviation)
    """
    return NotImplementedError
```

### Write the algorithm

Now open `SimpleUCB.py` in an editor and suppose we write this simple variation of UCB. Note that it inherits `Prototype.py` to emphasize the link. However, for the purposes of this tutorial we will ignore `do_not_ask_list` for simplicity.

```python
import numpy
from next.apps.CardinalBanditsPureExploration.Prototype import CardinalBanditsPureExplorationPrototype

class SimpleUCB(CardinalBanditsPureExplorationPrototype):

  def initExp(self,resource,n,R,failure_probability):
    resource.set('n',n)
    resource.set('failure_probability',failure_probability)
    resource.set('R',R)
    resource.increment('total_pulls',0)
    for i in range(n):
      resource.increment('Xsum_'+str(i),0.)
      resource.increment('T_'+str(i),0)

    return True

  
  def getQuery(self,resource,do_not_ask_list):
    n = resource.get('n')

    key_list = ['R','failure_probability']
    for i in range(n):
      key_list.append( 'Xsum_'+str(i) )
      key_list.append( 'T_'+str(i) )

    key_value_dict = resource.get_many(key_list)

    R = key_value_dict['R']
    delta = key_value_dict['failure_probability']

    sumX = []
    T = []
    for i in range(n):
      sumX.append( key_value_dict['Xsum_'+str(i)] )
      T.append( key_value_dict['T_'+str(i)] )

    T = numpy.array(T)
    mu = numpy.zeros(n)
    UCB = numpy.zeros(n)
    for i in range(n):
      if T[i]==0:
        mu[i] = float('inf')
        UCB[i] = float('inf')
      else:
        mu[i] = sumX[i] / T[i]
        UCB[i] = mu[i] + 2.*numpy.sqrt( 2.0*R*R*numpy.log( 4*T[i]*T[i]/delta ) / T[i] )

    index = numpy.argmax(UCB)

    return index

  def processAnswer(self,resource,target_index,target_reward):
    resource.increment_many({'Xsum_'+str(target_index):target_reward,'T_'+str(target_index):1,'total_pulls':1})
    
    return True

  def predict(self,resource):
    n = resource.get('n')

    key_list = ['R']
    for i in range(n):
      key_list.append( 'Xsum_'+str(i) )
      key_list.append( 'T_'+str(i) )

    key_value_dict = resource.get_many(key_list)
    R = key_value_dict['R']
    
    sumX = []
    T = []
    for i in range(n):
      sumX.append( key_value_dict['Xsum_'+str(i)] )
      T.append( key_value_dict['T_'+str(i)] )

    mu = numpy.zeros(n)
    prec = numpy.zeros(n)
    for i in range(n):
      if T[i]==0 or mu[i]==float('inf'):
        mu[i] = -1
        prec[i] = -1
      else:
        mu[i] = float(sumX[i]) / T[i]
        prec[i] = numpy.sqrt( R*R  / float(T[i]) )
    
    return mu.tolist(),prec.tolist()
```

### ResourceClient
In the above algorithm script, `resource` is a `ResourceClient` object and is how the algorithm interacts with the database. This object has many different ways of interacting with the system.
`NEXT/next/resource_client/ResourceClient.py`:
- `set(key,value)` : sets key, value (supports JSON serializable Python objects)
- `exists(key)`: returns True if key exists, else returns False
- `get(key)`: returns value for key 
- `get_many(key_list)` : returns dictionary with { key:value } pairs. All values are retrieved simultaneously from database 
- `increment(key,value)` : atomically increment a number by either an integer or float 
- `increment_many(key_value_dict)` : atomically increments all keys by the given values simultaneously
- `append_list(key,value)` : appends value to a Python list
- `get_list(key)` : returns Python list
- `daemonProcess(daemon_args,time_limit=300)` : DaemonProcess executes submissions in order, the next task only starting after the previous task has finished. These tasks are executed in a distributed fashion through the use of locks. This means that if the daemon process hits an edge case and enters an infinite loop or the process throws an exception, the lock may not be successfully released (we do some exception handling but shit happens). Be safe, please set a time_limit on your daemonProcess. If the task is still executing after this time, we will forcefully kill it without notice. Maximum time_limit before a kill signal is sent defaults to 5 minutes.  

### Alternative implementations
Clearly there are many ways we could have implemented this very simple UCB algorithm. For instance, we took advantage of the fact that the sufficient statistics of the algorithm are simple running sums and exploited the `increment` functionality of the `ResourceManager`. However, more advanced algorithms will require more complicated sufficient statistics and will require the use of the `daemonProcess` functionality. Below is an alternative implementation of `SimpleUCB` named `AlternativeUCB`.
```python
import numpy
from next.apps.CardinalBanditsPureExploration.Prototype import CardinalBanditsPureExplorationPrototype

class AlternativeUCB(CardinalBanditsPureExplorationPrototype):

  def initExp(self,resource,n,R,failure_probability):
    resource.set('n',n)
    resource.set('failure_probability',failure_probability)
    resource.set('R',R)
    resource.increment('total_pulls',0)
    UCB = []
    prec = []
    mu = []
    for i in range(n):
      UCB.append(float('inf'))
      mu.append(-1)
      prec.append(-1)
    resource.set('UCB',UCB)
    resource.set('mu',mu)
    resource.set('prec',prec)
    return True

  def getQuery(self,resource,do_not_ask_list):
    UCB = resource.get('UCB')
    index = numpy.argmax(UCB)
    return index

  def processAnswer(self,resource,target_index,target_reward):
    resource.increment('total_pulls',1)
    resource.append_list('answer_pairs',(target_index,target_reward))
    daemon_args_dict = {}
    resource.daemonProcess(daemon_args_dict)    
    return True

  def daemonProcess(self,resource,daemon_args_dict):
    answer_pairs = resource.get_list('answer_pairs')
    n = resource.get('n')
    R = resource.get('R')
    delta = resource.get('failure_probability')

    Xsum = numpy.zeros(n)
    T = numpy.zeros(n)
    for answer in answer_pairs:
      target_index,target_reward = answer
      Xsum[target_index] += target_reward
      T[target_index] += 1.

    UCB = numpy.zeros(n)
    prec = numpy.zeros(n)
    for i in range(n):
      if T[i]==0:
        mu[i] = float('inf')
        UCB[i] = float('inf')
        prec[i] = -1
      else:
        mu[i] = sumX[i] / T[i]
        UCB[i] = mu[i] + 2.*numpy.sqrt( 2.0*R*R*numpy.log( 4*T[i]*T[i]/delta ) / T[i] )
        prec[i] = numpy.sqrt( R*R  / float(T[i]) )
    
    resource.set('UCB',UCB.tolist())
    resource.set('mu',mu.tolist())
    resource.set('prec',prec.tolist())
    return True

  def predict(self,resource):
    mu = resource.get('mu')
    prec = resource.get('prec')
    return mu,prec
```

These algorithms are implemented very differently but do essentially the same thing. However, one may be much more efficient than the other. 

### Testing the algorithms
Now that the algorithms have been implemented, lets make sure they work as expected and compare their performance. Open up the file `NEXT/next/api/tests/test_api_cardinal_multiprocessing.py` and change the setting of `supported_alg_ids` to reflect
```
supported_alg_ids = ['SimpleUCB','AlternativeUCB']
```
and you may also note that you can set `num_clients` (the number of simulated, simultaneously operating participants) and the `total_pulls_per_client`. Using the workflow described above, stop the containers (with the option of removing the containers to delete all existing data), rsync up the new code, `docker-compose up` once the new code is uploaded, and point the relevant test script at the NEXT server. If everything is working, then the test script of *Terminal 3* will print lots of output and Docker in *Terminal 1* will print lots of logs. 

In a browser, navigate to `[public_dns_name]:8000/dashboard/experiment_list` and click on the most recent experiment created. This is the dashboard of the test experiment you just started. There are many resources available to you here including any exceptions logged by the system and participant data that can be downloaded and anayzed offline. In addition you have timing information:

![](http://nextml.github.io/NEXT/wiki_assets/NEXT-Developer-guide/alg_timing_1.png)


Note how `daemonProcess` times only register for `AlternativeUCB` since `SimpleUCB` does not use any `daemonProcess` functionality. Also note that the enqueued time is not insignificant for `daemonProcess` of `AlternativeUCB`, the way that it has been implemented, everytime `daemonProcess` is called it is pulling *the latest data from the database at that time*. This means that even if a `daemonProcess` job sat in the queue for a while, other jobs were running bfore it computing on the latest data.




### Troubleshooting  

Below are a number of common issues people run into. But in general, when an error occurs and you are trying to track it down, its best to first check the Backend Exceptions endpoint on the dashboard, if possible, then if that fails look at the Docker logs (scroll up in *Terminal 1* or pull the logs through the Docker daemon). But oftentimes errors occur when running the test scripts and the error will be returned to the test script and printed out.

#### When I run the test script I get the error 
```
requests.exceptions.ConnectionError: ('Connection aborted.', error(111, 'Connection refused'))
``` 
On the machine that is running the test script, did you remember to the enviornment variable pointing the test server at the running NEXT server with the command
```
export NEXT_BACKEND_GLOBAL_HOST=[public_dns_name]
```
where `[public_dns_name]` can be discovered by running
```
$ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] get-master [cluster-name]
```

#### When I run the test script I get the error
```
POST initExp response = {"meta": {"status": "FAIL", "message": "Failed to initialize experiment. Please verify that you have specified the correct application specific parameters.", "code": 400, "backend_error": "Traceback (most recent call last):\n  File \"/next_backend/next/apps/CardinalBanditsPureExploration/CardinalBanditsPureExploration.py\", line 327, in initExp\n    alg = utils.get_app_alg(self.app_id,alg_id)\n  File \"/next_backend/next/utils/utils.py\", line 138, in get_app_alg\n    return alg_class()\nTypeError: 'module' object is not callable\n"}}
```
Usually this occurs because something is wrong with the formatting of the script. For instance, `SimpleUCB.py` must be in a folder named `SimpleUCB`, the class name must be `SimpleUCB` that inherits `CardinalBanditsPureExplorationPrototype` and the `__init__.py` file must state `from .SimpleUCB import *`. If any of these are not satisfied then the algorithm will fail to import correctly and produce this error.

#### Some of the plots on the dashboard do not show up for some algorithms
Usually if this occurs, there will be exceptions that can be read using the endpoint on the dashboard. But if there are no exceptions but some plots are still not showing up, be careful that your algorithm never returns Infinity or NaN. This will prevent plots from rendering.

#### How do I inspect the local variables of an algorithm?
If your algorithm's output is very unexpected and staring at the code isn't helping, it can be useful to inspect what the internal state of the algorithm is, i.e. what it has saved in the database via the ResourceClient. At any time during the experiment you can navigate your browser to `[public_dns_name]:8000/api/experiment/[exp_uid]/[exp_key]` to see all the database data associated with your experiment, including the algorithms' local variables.



## Add a new application
When adding a new application, we highly recommend you start with a copy of an existing application and edit its contents. The reason being that there are many places where logs are recorded that the system assumes will always be there across apps. Thus, in what follows we will start with one application and create another, highlighting the places where we make changes. Because we just finished describing how to add an algorithm to `CardinalBanditsPureExploration` it makes sense to use this as the template for our new application. 

Before you start coding, think carefully about how you want your app to interact with the participant and what kinds of information you want to record and present on the dashboards. In this tutorial we will create a `PoolBasedClassification` app. An experiment 



## Modify NEXT's internal systems

Here we provide a *very* brief overview of NEXT's internal systems. 

### Docker
NEXT is built on [Docker](https://www.docker.com/) whose containers are orchestrated by [Docker-Compose](https://www.docker.com/docker-compose). An example of a `docker-compose.yml` file that orchestrates all the containers (this file is autogenerated on each launch due to instance-specific environmental variables) is as follows: 
```
######## CADVISOR #########
cadvisor:
  image: google/cadvisor:latest
  volumes:
    - /:/rootfs:ro
    - /var/run:/var/run:rw
    - /sys:/sys:ro
    - /var/lib/docker/:/var/lib/docker:ro
  ports:
    - "0.0.0.0:8888:8080"
####################################


######## MINION MACHINE #########
# minionredis:
#   image: redis
#   command: redis-server /database/next/database/CacheStore/redis.conf
#   volumes:
#    - next_backend:/database 

minionworker:
  build: next/base_docker_image
  command: ./next/broker/next_worker_startup.sh
  volumes:
   - .:/next_backend 
  working_dir: /next_backend
  links:
    - mongodb:MONGODB  
    - rabbitmq:RABBIT
    - rabbitmqredis:RABBITREDIS
  environment:
   - PYTHONUNBUFFERED=TRUE
   - CELERY_SYNC_WORKER_COUNT=6
   - CELERY_ASYNC_WORKER_COUNT=2
   - CELERY_THREADS_PER_ASYNC_WORKER=22
   - GIT_HASH=4e4f22fa326afb2c75b067014f3a40fe714285f3
   - PYTHONPATH=:/next_backend
####################################


######### API #########
nextbackenddocker:
  build: next/base_docker_image
  command: gunicorn  --worker-class=gevent -R --log-level=debug --logger-class=simple --reload -b 0.0.0.0:8000 -w 52 next.api.api:app
  volumes:
   - .:/next_backend
  working_dir: /next_backend
  ports:
    - "0.0.0.0:8000:8000" # gunicorn
  links:
    - rabbitmq:RABBIT
    - rabbitmqredis:RABBITREDIS
    - mongodb:MONGODB
  environment:
   - PYTHONUNBUFFERED=TRUE
   - PYTHONPATH=:/next_backend 
   # global url for dashboards on backend
   - NEXT_BACKEND_GLOBAL_HOST
   - NEXT_BACKEND_GLOBAL_PORT
   - GIT_HASH=4e4f22fa326afb2c75b067014f3a40fe714285f3
   - TERM=xterm
####################################



######### PERSISTENT STORE #########
mongodb:
  build: next/base_docker_image
  command: /usr/bin/mongod --smallfiles --rest
  volumes:
   - .:/next_backend 
   - /dump
   - /data/db
  working_dir: /next_backend
  expose:
   - "27017" 
  ports:
   - "0.0.0.0:28017:28017" # mongo http monitor

mongodbbackup:
  build: next/base_docker_image
  command: python ./next/database/daemon_database_backup.py
  volumes:
   - .:/next_backend 
  volumes_from:
   - mongodb
  working_dir: /next_backend
  links:
   - mongodb:MONGODB  
  environment:
   - NEXT_BACKEND_GLOBAL_HOST
   - PYTHONPATH=:/next_backend
   - PYTHONUNBUFFERED=TRUE
   - AWS_ACCESS_ID
   - AWS_SECRET_ACCESS_KEY
   - AWS_BUCKET_NAME
####################################


######### RABBITMQ #########
rabbitmq:
  image: rabbitmq:3-management
  ports:
   - "0.0.0.0:15672:15672"

rabbitmqredis:
  image: redis

rabbitmqmonitor:
  build: next/base_docker_image
  command: python ./next/broker/cluster_monitor.py
  volumes:
   - .:/next_backend 
  working_dir: /next_backend
  links:
    - rabbitmq:RABBIT
    - rabbitmqredis:RABBITREDIS
  environment:
   - PYTHONPATH=:/next_backend
   - PYTHONUNBUFFERED=TRUE
###########################
```

While NEXT was designed to be used in a distributed environment, we found that for the vast majority of use cases one large machine more than suffices (e.g. a c3.8xlarge on EC2 with 32 cores). Thus, while very possible, at the moment it requires a couple extra manual steps to setup a distributed version of NEXT. Essentially, one would have several clones of the `MINION MACHINE` container while all other containers could be on another, single machine. These minion workers are where actual computation is done to compute new queries and perform model updates. The Docker ecosystem provides tools to automate this process, but it is not too bad to launch separate machines manually (assuming they don't go down!) and set them up appropriately. The easiest way to do this is to make a master and minion docker-compose file and rsync accordingly. 

### API

For our API we use [Flask](flask.pocoo.org) with the [Blueprints](http://flask.pocoo.org/docs/0.10/blueprints/) extension served by [gunicorn](http://gunicorn.org/). The top of the API hierarchy is `NEXT/next/api/api.py` which will route requests to `NEXT/next/api/resources`, `NEXT/next/dashboard/` (the experiment dashboards), and `NEXT/next/query_page` (the optional GUI page participants can use to answer queries). The files `resource_manager.py` and `api_util.py` are merely helper functions for the API scripts.  

We did not put our gunicorn workers behind [NGINX](https://www.nginx.com/) as is sometimes recommended because we saw no performance difference and the simplicity of our system did not warrant complex routing. However, it is very easy to add NGINX as an additional Docker container and configure it appropriately for your specific application.

### Database

NEXT uses MongoDB as its primary data store which stores application data and logs. The schema for the document structure for most of the apps is documented in this [spreadsheet](https://docs.google.com/spreadsheets/d/1a6BUiH8Cf6K2PrWft6UECskCE7A3ZSPinzQzBepPtdE/edit?usp=sharing). We are aware that people have very strong opinions on databases, so to the best of our ability we abstracted away the specific database API to a general API defined in `NEXT/next/database_client/PermStore/PermStore.py`. Thus, if one wants to switch out MongoDB for some other database, they merely need to implement and replace the functions of `PermStore.py` and replace the `mongodb` Docker container. 

#### Database Hierarchy 

The file structure relevant to the database is given as follows:
```
NEXT 
└───local
└───examples
└───ec2
└───next
    ├───api
    ├───apps
    ├───base_docker_image
    ├───broker
    ├───dashboard
    ├───query_page
    ├───database
    |   |   daemon_database_backup.py
    |   |   database_backup.py
    |   |   database_lib.py
    |   |   database_backup.py
    ├───database_client
    |   └───CacheStore
    |   |   |   CacheStore.py
    |   |   |   redis.conf
    |   |   |   __init__.py
    |   └───PermStore
    |   |   |   PermStore.py
    |   |   |   __init__.py
    |   |   DatabaseAPI.py
    |   |   __init__.py
    ├───logging_client
    |   |   LoggerAPI.py
    |   |   __init__.py
    ├───resource_client
    |   |   ResouceClient.py
    |   |   __init__.py
    ├───utils
    │   constants.py
    │   __init__.py
```

The directory `NEXT/next/database` contains utility files for automatically backing up and manually restoring the database. The script that runs in the background to automatically back up the database is given in the `mongodbbackup` Docker container. 

#### Database client

If you want to access the database generally from anywhere in NEXT, you want to use `NEXT/next/database_client/DatabaseAPI.py`. `DatabaseAPI.py` abstracts `PermStore.py` for historical reasons having to do with abstracting the use of a cache versus a permanent store to the application. By default, the cache store is turned off so `DatabaseAPI.py` merely acts as a pass-through to `PermStore.py` (see [Legacy database cache support](#legacy-database-cache-support)). 

#### Logging client

To see examples of how logging is performed inspect any one of the main app files (e.g. `NEXT/next/apps/CardinalBanditsPureExporation/CardinalBanditsPureExporation.py`). Logs contain timing information, exceptions, and algorithm evaluation information. Logs are stored in the permanent store and are handled by `NEXT/next/logging_client/LoggerAPI.py` the analogous script to `DatabaseAPI.py`.  

#### Resource Client

One of the objectives of NEXT was to be simultaneously flexible to different active learning applications and make it very simple to implement algorithms. That is, someone who just wants to implement an active learning algorithm should only need a simple API for the database where they don't need to worry about namespaces. The resource client is the result of this goal, see  [Implement the Prototype](#implement-the-prototype) to learn more about how its used. Clearly, `ResourceClient.py` is nothing more than a heavily simplified version of `DatabaseAPI.py`.  

#### Legacy database cache support
As discussed above, NEXT was setup with a distributed environment in mind but we found that a single machine almost always suffices for most applications. In a distributed environment we invisioned a permanant store that required network communication to access and a local cache on each minion worker that would sync with the permanent store on the master. This would improve performance as a local copy of the database was always available in memory (the cache was implemented in Redis). You can see in the above docker-compose file that the database cache is commented out because we found no performance gain when the entire system is on a single machine. This makes sense as our permanent store (MongoDB) has its own in-memory cache thus Redis was just a duplicate. We chose to leave the cache code in so you may see it show up certain places as it is easy to get it up and working again in a distributed environment. 

### Job queue management

We manage job management with [Celery](www.celeryproject.org) and [RabbitMQ](https://www.rabbitmq.com). The celery workers are on the `minionworker` container. Results as well as other temporary queue information is stored in Redis in the `rabbitmqreddis` container. The actual queues are maintained by RabbitMQ in the `rabbitmq` container. The `rabbitmqmonitor` container continuously makes sure workers are active and will automatically start sending work to new workers that subscribe to the queues in RabbitMQ (e.g. perhaps additional slave machines). 

The file structure relevant to job management is given as follows:
```
NEXT 
└───local
└───examples
└───ec2
└───next
    ├───api
    ├───apps
    ├───base_docker_image
    ├───broker
    |   └───celery_app
    |   |   |   celery_broker.py
    |   |   |   tasks.py
    |   |   |   __init__.py
    |   |   broker.py
    |   |   cluster_monitor.py
    |   |   next_worker_startup.sh
    |   |   __init__.py
    ├───dashboard
    ├───query_page
    ├───database
    ├───database_client
    ├───logging_client
    ├───resource_client
    ├───utils
    │   constants.py
    │   __init__.py
```

#### Asynchronous versus synchronous

`getQuery` and `processAnswer` requests are treated as asynchronous because multiple participants could be interacting with the system and each request does not need to be handled in any particular order, it just needs to be served. Jobs of this kind are initialized by a call to `applyAsync` in `NEXT/next/broker/broker.py`. See an example in `NEXT/next/api/resources/get_query.py` or the last lines of `predict` in `NEXT/next/apps/PoolBasedTripletMDS/PoolBasedTripletMDS.py`.

Other times, one wants to submit jobs to a queue that must be performed in order, one after the other so that one job is started only after the last job is finished. These special kind of queues are managed by a `namespace` keyword (often this will be a unique identifier of a particular implemented algorithm). Jobs of this type are initialized by a call to `applySyncByNamespace` in `NEXT/next/broker/broker.py`. See an example in `NEXT/next/resource_client/ResourceClient.py`. 

Namespaces are assigned to workers in a round-robbin fashion. Each algorithm is assigned a unique namespace and the first time a `daemonProcess` job is submitted, it is assigned to a worker. So as long as the number of algorithms is no more than the number of synchronous workers, each algorithm has a dedicated worker to process its `daemonProcess` jobs. Otherwise, multiple algorithms might share the same worker and the jobs will be processed in the order in which they are received (i.e. they are not necessarily given equal time). See below on the relevant knobs to tune for workers. 

#### Celery workers and the database
The workers receive jobs in `NEXT/next/broker/celery_app/tasks.py`. One notes that a `DatabaseAPI` and a `LoggerAPI` are initialized here and passed into the method evaluated by the worker. This may seem strange so an explanation is necessary. When celery workers are started up, they run this script once meaning the  `DatabaseAPI` and a `LoggerAPI` objects are initialized once and the connections to the database are *maintained*. If a connection was closed and opened every time a request was made there would be significant delays. For similar reasons, the `DatabaseAPI` object also supports job submission which is used in  the last lines of `predict` in `NEXT/next/apps/PoolBasedTripletMDS/PoolBasedTripletMDS.py` and `NEXT/next/resource_client/ResourceClient.py`. 

#### Configuration  

The job management configuration (e.g. for Celery + RabbitMQ + Redis) is spread throughout many files. The number of asynchronous and synchronous workers are set in the `docker-compose.yml` file that are initially set in the `next_ec2.py` script. Some Celery, RabbitMQ, and Redis settings are set in `NEXT/next/constants.py`. Celery worker configurations are set in `NEXT/next/broker/next_worker_startup.sh`.  

For different workloads, it is not obvious what the optimal settings are for Celery workers. At of writing this, the configuration for a c3.8xlarge machine with 32 cores is specified with
- 6 synchronous workers each with concurrency 1, prefetch multiplier 1
- 2 asynchronous workers each with concurrency 22, prefetch multiplier 4

Note that this amount of concurrency exceeds the number of cores but stress tests do not indicate a slow down suggesting that some workers may be using the CPU while others wait on IO or communication with the queues. This configuration was reached by a very unscientific process of trial and error, your application may enjoy a better configuration. Optimizing the configuration for a given number of cores is an open problem for NEXT.