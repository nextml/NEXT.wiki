## Quickstart

  This section aims to launch NEXT and replicate the NEXT experiments in as few commands as possible. For a more detailed introduction, the reader should continue on to the [next section](https://github.com/kgjamieson/NEXT/wiki/NEXT-EC2-Launch-Tutorial#launching-next-on-ec2) of this tutorial.

  Export AWS credentials (i.e. set environmental variables), Git the code (download the latest version of the code), launch a new EC2 instance in the cloud, and run NEXT. Begin by opening up a terminal and executing the following commands:

  ```
  $ export AWS_SECRET_ACCESS_KEY = your_secret_aws_access_key_here
  $ export AWS_ACCESS_KEY_ID = your_aws_access_key_id_here
  $ git clone https://github.com/kgjamieson/NEXT.git
  $ sudo pip install boto
  $ cd NEXT/ec2
  $ python next_ec2.py --key-pair=<keypair> --identity-file=<key-file> \
    launch <cluster-name>
  ```

  To replicate the NEXT experiments, export your public DNS, run the examples script, and rsync the code to EC2:

  ```
  $ python NEXT/ec2/next_ec2.py --key-pair=<keypair> --identity-file=<key-file> \
    get-master <cluster-name>
  $ export NEXT_FRONTEND_BASE_GLOBAL_HOST=your_public_ec2_DNS_here
  $ export NEXT_FRONTEND_BASE_GLOBAL_PORT=8001
  $ python NEXT/examples/run_examples.py
  ```

  The replica experiment dashboards should now be running on:

  ```
  http://your_public_ec2_DNS_here:8000/dashboard/experiment_list
  ```
  And experiment query pages accessible at:

  ```
  http://your_public_ec2_DNS_here:8000/query/query_page/<app_id>/<exp_uid>/<exp_key>
  ```