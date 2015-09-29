## Single-command research replication

Replicating the NEXT experiments is easy. Once you have NEXT running on an EC2 instance, you can launch the NEXT experiment replicas in one command:
  ```
  $ cd NEXT/examples/
  $ python run_examples.py
  ```
You can view these experiments dashboard pages at:
  ```
  http://your_public_ec2_DNS_here:8000/dashboard/experiment_list
  ```

And explore the query pages (e.g. user facing data collection pages) here:
  ```
  http://your_public_ec2_DNS_here:8000/query/query_page/query_page/[exp_uid]/[exp_key]
  ```

## Some experiment information

Interested users should refer to the [NEXT](http://www.cs.berkeley.edu/~kjamieson/resources/next.pdf) paper for an in-depth discussion, but some *very* high level information is provided here. 

The `run_experiments.py` script initializes 3 experiments from `NEXT/examples/` using the `Experiment` resource from the NEXT API. Once initialized in EC2, the output URLs to the experiment query pages can be crowdsourced on [mechanical turk](https://www.mturk.com/mturk/welcome), or simply shared with colleagues and friends. 

The example experiment's metadata and `init` scripts are located in the following directories in `NEXT/examples/`:
  - `cartoon_dueling`: a Stochastic Dueling Borda Bandits experiment in the Pure Exploration setting, where users select the funnier of two possible captions for a given cartoon. ![Imgur](http://i.imgur.com/dHshlkK.png)
  - `cartoon_tuple`: a Tuple Bandits Pure Exploration experiment, where users pick the funniest caption out of a set of captions for a given cartoon. ![Imgur](http://i.imgur.com/e3LRTF4.png)
  - `strange_fruit_triplet`: a pool-based Active Non-metric Multidimensional Scaling (MDS) experiment, where users choose one of two strange fruit-like objects that looks most similar a third (e.g. is A or B more similar to C). ![Imgur](http://i.imgur.com/OJ74XIr.png)