## Goal
To launch an experiment. After we launch, we will be able to see the dashboard/query page/experiment list.

## Prereqs
* a NEXT machine must be launched (on EC2). More documentation can be found at [EC2 Launch].
* the proper environment variables must be exported. More documentation can be found at [Account quickstart].

[EC2 Launch]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial-Part-2:-EC2-Launch
[Account quickstart]:https://github.com/nextml/NEXT/wiki/NEXT-Reference:-AWS-Account-Quickstart

## Launching an experiment
Before we run the examples, we have to tell our computer where NEXT is running. To do this, we run the command

``` shell
export NEXT_BACKEND_GLOBAL_HOST=[public dns]  # found at AWS > EC2 > [click on instance] > Public DNS
```

Once this is done, we can run the examples in `NEXT/examples`. For example, we can run

``` shell
cd NEXT/examples/strange_fruit_triplet
python experiment_triplet.py
```

This will launch an experiment an experiment for us (and also print out an experiment ID, etc). We can visit the list of experiments at `http://[public-dns]:8000/dashboard/experiment_list`, which lists the experiment IDs and date created.

The experiment list:<br>
<img width="50%" src="http://i.imgur.com/eIS7EU4.png" />

The question that a participant in your experiment will see:<br>
<img src="http://i.imgur.com/jfPoNKK.png" width="20%" />

*Note: many examples of launching experiments are available at [`NEXT/examples`],
for example [`NEXT/examples/cartoon_dueling/experiment_dueling.py`]. Running these
files will launch an experiment for you.*

## Notes for algorithm designer
Launching other experiments can be adapted from the examples. Given that you want to run under a specific app, the `experiment_<app>.py` shouldn't change too much -- values should be changed. To add your algorithm to the algorithms this experiment chooses from, add your algorithm in `alg_list` by editing the list that includes algorithm titles.

``` python
## for strange_fruit_triplet/experiment_triplet.py
# old
alg_ids = ['RandomSampling', 'CrowdKernel']
# new, with your algorithm added
alg_ids = ['RandomSampling', 'CrowdKernel', 'yourAlg']
```

More documentation on developing an algorithm can be found in [Algorithms].
[`NEXT/examples/cartoon_dueling/experiment_dueling.py`]:https://github.com/nextml/NEXT/blob/master/examples/cartoon_dueling/experiment_dueling.py
[`NEXT/examples`]:https://github.com/nextml/NEXT/tree/master/examples
[Algorithms]:https://github.com/nextml/NEXT/wiki/NEXT-Tutorial-Part-1.1:-Algorithms
[AWS account quickstart]:https://github.com/nextml/NEXT/wiki/NEXT-Reference:-AWS-Account-Quickstart