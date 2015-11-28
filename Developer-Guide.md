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
Let's begin by creating the folder `SimpleUCB` that contains a file `SimpleUCB.py` and put it in `NEXT/next/apps/CardinalBanditsPureExploration/algs` so that your file structure looks like this (assume that a `RandomSamping` algorithm already exists):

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

  def getQuery(self,resource):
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

Now open `SimpleUCB.py` in an editor and suppose we write this simple variation of UCB. Note that it satisfies the Prototype.py interface but we will ignore `do_not_ask_list` for simplicity.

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
        prec[i] = numpy.sqrt( R*R  / T[i] )
    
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
    resource.set('mu',tmp)
    resource.set('prec',tmp)
    return True

  def getQuery(self,resource,do_not_ask_list):
    UCB = resource.get('UCB')
    index = numpy.argmax(UCB)
    return index

  def processAnswer(self,resource,target_index,target_reward):
    resource.increment('total_pulls',1)
    resource.append_list('answer_pairs',(target_index,target_reward))
    daemon_args_dict = {}
    resource.daemonCompute(daemon_args_dict)    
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
        prec[i] = numpy.sqrt( R*R  / T[i] )
    
    resource.set('UCB',UCB.tolist())
    resource.set('mu',mu.tolist())
    resource.set('prec',prec.tolist())
    return True

  def predict(self,resource):
    mu = resource.get('mu')
    prec = resource.get('prec')
    return mu,prec
```

These algorithms are implemented very differently but do essentially the same thing. However, one may be much more efficient than the other. Compare them using the test scripts and look at the timing comparisons on the dashboard!

## Add a new application
Coming soon.

## Modify NEXT's internal systems
Coming soon.