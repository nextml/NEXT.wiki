## Simple active learning experiment replication

Because NEXT aims to make it easy to reproduce empirical active learning results, we provide a simple command to initialize the experiments performed in [this study](http://www.cs.berkeley.edu/~kjamieson/resources/next.pdf). 

The following assumes you have already successfully launched a NEXT machine on EC2. If you have not done that yet, see the [NEXT EC2 Launch Tutorial](https://github.com/nextml/NEXT/wiki/NEXT-EC2-Launch-Tutorial).

First, in a new terminal (just on your local machine or any machine with the NEXT code repository and Python), export your AWS credentials and use `get-master` to obtain your public EC2 DNS.
```
$ export AWS_SECRET_ACCESS_KEY=[your_secret_aws_access_key_here]
$ export AWS_ACCESS_KEY_ID=[your_aws_access_key_id_here]
$ export AWS_BUCKET_NAME=[your_aws_bucket_name_here]
$ cd NEXT/ec2
$ python next_ec2.py --key-pair=[keypair] --identity-file=[key-file] get-master [cluster-name]
```

Then export this public EC2 DNS.
```
$ export NEXT_BACKEND_GLOBAL_HOST=[your_public_ec2_DNS_here]
$ export NEXT_BACKEND_GLOBAL_PORT=8000
```

Now you can execute `./examples/run_examples.py` to initialize and launch the NEXT experiments.
```
$ cd ../examples
$ python run_examples.py
```
Once initialized, this script will return a link that you can distribute yourself or post as a HIT on [Mechanical Turk](https://www.mturk.com/mturk/welcome). Visit:

`http://[your_public_ec2_DNS_here]:8000/query/query_page/query_page/[exp_uid]/[exp_key]` 

where `[exp_uid]` and `[exp_key]` are unique identifiers for each of the respective Dueling Bandits Pure Exploration, Active Non-Metric Multidimensional Scaling (MDS), and Tuple Bandits Pure Exploration experiments respectively that were just created.

Navigate to the `strange_fruit_triplet` query link (the last one that printed out to your terminal) and answer some questions! Doing so will provide the system with data you can view and interact with in the next step.

### Accessing NEXT experiment results, dashboards, and data visualizations

You can access interactive experiment dashboards and data visualizations at by clicking experiments at:
- `http://[your_public_ec2_DNS]:8000/dashboard/experiment_list`

And obtain all logs for an experiment through our RESTful API, visit:
- `http://[your_public_ec2_DNS]:8000/api/experiment/[exp_uid]/[exp_key]/logs`

Where, again, `[exp_uid]` corresponds to the unique Experiment ID shown on the experiment dashboard pages.

## Some experiment information

Interested users should refer to the [NEXT](http://www.cs.berkeley.edu/~kjamieson/resources/next.pdf) paper for an in-depth discussion, but some *very* high level information is provided here. 

The `run_experiments.py` script initializes 3 experiments from `NEXT/examples/` using the `Experiment` resource from the NEXT API. Once initialized in EC2, the output URLs to the experiment query pages can be crowdsourced on [mechanical turk](https://www.mturk.com/mturk/welcome), or simply shared with colleagues and friends. 

The example experiment's metadata and `init` scripts are located in the following directories in `NEXT/examples/`:
  - `cartoon_dueling`: a Stochastic Dueling Borda Bandits experiment in the Pure Exploration setting, where users select the funnier of two possible captions for a given cartoon. ![Imgur](http://i.imgur.com/dHshlkK.png)
  - `cartoon_tuple`: a Tuple Bandits Pure Exploration experiment, where users pick the funniest caption out of a set of captions for a given cartoon. ![Imgur](http://i.imgur.com/e3LRTF4.png)
  - `strange_fruit_triplet`: a pool-based Active Non-metric Multidimensional Scaling (MDS) experiment, where users choose one of two strange fruit-like objects that looks most similar a third (e.g. is A or B more similar to C). ![Imgur](http://i.imgur.com/OJ74XIr.png)