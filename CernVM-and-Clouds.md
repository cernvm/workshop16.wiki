# CernVM and Clouds

## Synopsis

* Instantiate a condor cluster on Amazon EC2 or CERN OpenStack
* Run a distributed analysis job using a single master node and multiple worker nodes

## Preparation: A Local "Command & Control" CernVM

Amazon EC2 comes with a web interface and with a command line interface.  For this tutorial, you have got an Amazon EC2 user name (cvmws16-XX) as well as a password, an API access key, and a corresponding secret key.  This will be in the following ``$YourUserName``, ``$YourPassword``, ``$YourAccessKey``, ``$YourSecretKey``. The password is required for web login. The access key and the secret key are required for the command line interface.

The Amazon EC2 command line interface tools are installed in CernVM.  We will use a CernVM on the local laptop to start more virtual machines on Amazon EC2.  We want to start a master-worker setup, consisting of 1 makeflow master node and 2 makeflow worker nodes.

The situation is similar for CERN OpenStack.  To access the OpenStack cloud, we can use the ``nova`` and ``glance`` tools that are installed in CernVM.  In order to access OpenStack, [subscribe to the service](https://clouddocs.web.cern.ch/clouddocs/tutorial_using_a_browser/subscribe_to_the_cloud_service.html) and download from the [web interface](https://openstack.cern.ch) under ``Access & Security``, ``API Access`` your OpenStack RC file.

In order to start the local CernVM:

1. Install vagrant
2. Open a terminal on your laptop, create a new directory for this tutorial (``$TutorialHome``) and change to it
3. Run within the ``$TutorialHome`` directory:

        vagrant init cernvm/3-prod
        vagrant up
        vagrant ssh

4. You are now inside the virtual machine as user ``vagrant``.  Change directory to ``/vagrant``, which is ``$TutorialHome`` shared with your VM.

## Settle in Amazon EC2

To get an overview of the options, you can use ``$YourUserName`` and ``$YourPassword`` and sign in to the web console https://cvmws16.signin.aws.amazon.com/console.  The web console is also useful to watch the state of VMs and other settings.

For the next few steps, we will use the command line interface in CernVM:

1. Browse to ``/vagrant`` and set your access key and secret key:

        export AWS_ACCESS_KEY="$YourAccessKey"
        export AWS_SECRET_KEY="$YourSecretKey"

2. Create a "security group".  A security group in Amazon EC2 is a way to define firewall rules. The master node need to have certain port openings.  Once create, verify your security group using ``ec2-describe-group``.

        ec2-create-group secgroup-$YourUserName -d "open TCP and UDP ports for makeflow, condor, and squid"
        ec2-authorize secgroup-$YourUserName -P tcp -p 9123
        ec2-authorize secgroup-$YourUserName -P udp -p 9123
        ec2-authorize secgroup-$YourUserName -P tcp -p 9618
        ec2-authorize secgroup-$YourUserName -P udp -p 9618
        ec2-authorize secgroup-$YourUserName -P tcp -p 41000-42000
        ec2-authorize secgroup-$YourUserName -P udp -p 41000-42000
        ec2-authorize secgroup-$YourUserName -P tcp -p 3128

3. Create an ssh keypair that lets you login to your machines once booted.  This key pair is create for all your virtual machines in this tutorial.

        ec2-create-keypair key-$YourUserName > key-$YourUserName.pem
        chmod 0600 key-$YourUserName.pem

4. Register the CernVM AMI (Amazon Machine Image) for your account. We will use the publicly available CernVM image on Amazon. Normally, you would also upload a CernVM image to an S3 bucket you own but we will skip this step for this tutorial.  The command returns an AMI ID. Please write it down. This is in the following ``$YourAmiId``.

        ec2-register cernvm3/cernvm-3.6.5.fat.manifest.xml -a x86_64 --kernel aki-919dcaf8 -d "CernVM image for $YourUserName" -n $YourUserName

## Settle in CERN OpenStack

Using your downloaded OpenStack RC file, follow the [CernVM instructions](http://cernvm.cern.ch/portal/openstack) to upload a CernVM image to your project.  Just stop after the ``glance image-create`` command, the ``nova boot`` command to start the master is part of the next section.

Create a key pair with

    ssh-keygen -f key-$YourUserName.pem -N ""
    nova keypair-add --pub-key key-$YourUserName.pem.pub key-$YourUserName

## Start the Master

We are now set to start virtual machines.  We will use contextualization to create a CernVM master node and two CernVM worker nodes.  The master node acts as a condor master, the condor submit node, and as a software cache for the worker nodes.

1. Create a file ``master.context.amiconfig`` with the following content

        [amiconfig]
        plugins=cernvm squid condor
        
        [cernvm]
        extra_repositories = cvmws16.cern.ch|cernvm-webfs.cern.ch|LS0tLS1CRUdJTiBQVUJMSUMgS0VZLS0tLS0KTUlJQklqQU5CZ2txaGtpRzl3MEJBUUVGQUFPQ0FROEFNSUlCQ2dLQ0FRRUF2amxibElUUWJQYVJLNDhiY0FLTQpHaytvZFBMUkxqNE1lTHNOd1QwMjk3MVFpMmpuYzJLdzJCbU9OaWtlWGYvSFpvUVkzWVBIaVBkZGpGdUFFcGZXCmJRZTNkWmRIeVZuTmlOcnVYaVBXdVFlM2pFRnE0dFhreXNhaG9oZHQyM2M0cmlRajY4MTFmMUhEUGlsNnhBWE8KWHpHVE1VYnhoWXlhdzVWOHBvcCs1RTZUTENFTjBPZHBaUzhHY0wrdFh1TnpRWVh4aVdueXhROTBXbzR6aG0rbgpMUTc0b0Ewd0JRNDZDeE9BZ0lHQkdGaDE4VVppTFZZdStHYlY3cEE5T1kvVVRQVlRsS0F4V2tYYmFIQm1HQlZyCnJ6VDcvWGd5WVZyQlJtNGJVcEFnaXZ1cWNTWTVSSWJnOEpmelZlYTd2aG9CWXdNOTNTWVdMTHlQMnlMczdhQWMKVFFJREFRQUIKLS0tLS1FTkQgUFVCTElDIEtFWS0tLS0tCg==

        [squid]
        backends = cvmfs-stratum-one.cern.ch,cernvmfs.gridpp.rl.ac.uk,cvmfs.racf.bnl.gov,cernvm-webfs.cern.ch,hepvm.cern.ch
        cache_dir_size = 1000
        
        [condor]
        use_ips=true
        lowport=41000
        highport=42000
        condor_user=condor
        condor_group=condor
        condor_secret=secret
        uid_domain=*

  Next, create a file ``master.context.cloudinit`` with the content

        users:
          - name: condor-submit

  Combine the two contexts into a single file with

        amiconfig-mime master.context.cloudinit:cloud-config master.context.amiconfig:amiconfig-user-data \
          > master.context

2. Start the master virtual machine.  For OpenStack, run

        nova boot vm-$YourUserName-00 --image "CernVM 3" --flavor m2.small --key-name key-$YourUserName --user-data master.context

  For EC2, run

        ec2-run-instances $YourAmiId -n 1 -k key-$YourUserName -t m1.small -f master.context -g default -g secgroup-$YourUserName

  The ``-t`` option selects the type of virtual hardware; see the Amazon website for an overview about what you can get.  You get back a reservation, which means your machine is scheduled for instantiation.  Your also get back an instance id, like ``i-123abc``.  This is in the following ``$MasterInstanceId``.  

  Don't forget to stop your virtual machines when you're done with ``ec2-terminate-instances`` or ``nova delete``.

3.  Check the status of your virtual machine using

        nova list --name vm-$YourUserName-00

  for OpenStack or for EC2

        ec2-describe-instances $MasterInstanceId

  You can run the command multiple times.  At some point, the instance should be in "running" state (EC2) or "active" state (OpenStack).  Only on EC2, check with

        ec2-describe-instance-status $MasterInstanceId

  for reachability and wait until the virtual machine is fully reachable. Finally, check with

        ec2-get-console-output $MasterInstanceId

for console output and wait until booting has started. You can also check you virtual machine in the web interface.

4. Find out the public IP and private IP (inside Amazon network) of the master node using ``ec2-describe-instances`` or ``nova list``. We will call this ``$MasterPublicIp'' and ``$MasterPrivateIp'' in the following.  For OpenStack, there is only one IP which we can use interchangeably for public and private IP.  Check you new virtual machine by logging in via ssh:

        ssh -i key-$YourUserName.pem root@$MasterPublicIp

and logout again.  As you can see, your virtual machine has been contextualized with your ssh key so that you can use it to get root access.

## Start the Workers

Now it's time to create a context for the worker virtual machines.

1. Create a file ``worker.context`` with the following content

        [amiconfig]
        plugins=cernvm condor

        [cernvm]
        extra_repositories = cvmws16.cern.ch|cernvm-webfs.cern.ch|LS0tLS1CRUdJTiBQVUJMSUMgS0VZLS0tLS0KTUlJQklqQU5CZ2txaGtpRzl3MEJBUUVGQUFPQ0FROEFNSUlCQ2dLQ0FRRUF2amxibElUUWJQYVJLNDhiY0FLTQpHaytvZFBMUkxqNE1lTHNOd1QwMjk3MVFpMmpuYzJLdzJCbU9OaWtlWGYvSFpvUVkzWVBIaVBkZGpGdUFFcGZXCmJRZTNkWmRIeVZuTmlOcnVYaVBXdVFlM2pFRnE0dFhreXNhaG9oZHQyM2M0cmlRajY4MTFmMUhEUGlsNnhBWE8KWHpHVE1VYnhoWXlhdzVWOHBvcCs1RTZUTENFTjBPZHBaUzhHY0wrdFh1TnpRWVh4aVdueXhROTBXbzR6aG0rbgpMUTc0b0Ewd0JRNDZDeE9BZ0lHQkdGaDE4VVppTFZZdStHYlY3cEE5T1kvVVRQVlRsS0F4V2tYYmFIQm1HQlZyCnJ6VDcvWGd5WVZyQlJtNGJVcEFnaXZ1cWNTWTVSSWJnOEpmelZlYTd2aG9CWXdNOTNTWVdMTHlQMnlMczdhQWMKVFFJREFRQUIKLS0tLS1FTkQgUFVCTElDIEtFWS0tLS0tCg==

        [condor]
        condor_master=$MasterPrivateIp
        use_ips=true
        lowport=41000
        highport=42000
        condor_user=condor
        condor_group=condor
        condor_secret=secret
        uid_domain=*

        [ucernvm-begin]
        cvmfs_http_proxy=http://$MasterPrivateIp:3128
        [ucernvm-end]

2. Start 2 worker nodes by

        ec2-run-instances $YourAmiId -n 2 -k key-$YourUserName -t m1.small -f worker.context -g default -g secgroup-$YourUserName

  or

        nova boot vm-$YourUserName-01 --image "CernVM 3" --flavor m2.small --key-name key-$YourUserName --user-data worker.context
        nova boot vm-$YourUserName-02 --image "CernVM 3" --flavor m2.small --key-name key-$YourUserName --user-data worker.context

  As with the master node, wait until you can ssh to both of the worker nodes.

## Checking Condor

It can take a moment until the condor master and the condor workers found each other.  On the master node, you can use the commands ``condor_status`` to show the list of available worker nodes and ``condor_status -any`` to show the list of recognized services.  The condor logs are in ``/var/lib/condor/log/condor``.

Once available, let's submit a little test job from the Condor master node.

1. On the master node, switch to the ``condor-submit`` user:

        su - condor-submit

2. Create a file ``hello_world.job`` with the contents

        Universe   = vanilla
        Executable = /bin/hostname
        Output = hello_world.stdout
        Error = hello_world.stderr
        Log = hello_world.log
        Queue

3. Run ``condor_submit hello_world.job``.  You can check the queue status with ``condor_q``.  Check the output of the hello_world files.

## Distributed Calculation of Pi

We calculate PI by randomly shooting points into a square with side length 2 that encloses a circle with radius
r = 1. Of all the trial we count how many points ended up within the circle. This workload can be well parallelized. We use the [makeflow](http://ccl.cse.nd.edu/software/makeflow/) system to run this workload via condor on multiple nodes.

On the master node, switch to the ``condor-submit`` user, copy the makeflow file to a local directory and run it

    cp /cvmfs/cvmws16.cern.ch/mcpi/mcpi.makeflow .
    makeflow -T condor mcpi.makeflow

Find your output in ``PI`` and a diagnostic information in ``mcpi.makeflow.condorlog`` and ``mcpi.makeflow.makeflowlog``.  You can use `makeflow -c mcpi.makeflow` to clean up and remove the output files.

## Bonus: Distributed Betweeness

In the following, we will use Make ow to analyze a graph of airport networks. A common analysis on graphs is to find out which of the vertices are important (for a suitable definition of "important").  A function that rates the vertices
of a graph is called a _centrality_.  In the following, we will deal with the _betweenness centrality_. Let ``f(s, t)`` be the number of shortest paths between the vertices ``s`` and ``t`` and ``f'(s, t, v)`` the number of shortest paths between ``s`` and ``t`` via ``v``.  Betweenness is then defined as

    \sum_{s, t \in V, s != t != v} f'(s, t, v) / f(s, t)
  
That means:  a vertex ``v`` that is on many shortest ``s - t``-paths is rated high.  Such vertices are usually hubs or router vertices such as motorway junctions. 

The computation of betweenness is nicely parallelizable.  We won't go into details but on a higher level, we can compute a value for every vertex of the graph independently (the _betweeness dependency_) and merge these values in a final step to get the betweeness of the vertices.

There are three programs in /cvmfs/cvmws16.cern.ch/hubs: ``betweenness``, ``dependency``, and ``dsum``. They can be used to compute the betweenness of graphs,either in one go (``betweenness``), or by computing the dependencies of small chunks
of vertices (``dependency``) and then summing up the partial results (``dsum``). There are also several graphs in /cvmfs/cvmws16.cern.ch/hubs. The data is in ASCII format and represents linewise ``s - t`` pairs for numbered vertices.

  * The complete graph (every node directly connected to every node) with 32 vertices
  * A star with 32 vertices
  * A 2d grid with 3 rows and 3 columns
  * A [small world](https://en.wikipedia.org/wiki/Small-world_network) graph with 4096 nodes
  * A graph representing 3219 major airports and the airline routes between them (see [http://openflights.org/data.html](http://openflights.org/data.html))

Let's go for the airport data in routes.graph.

1. On the master node, switch to the ``condor-submit`` user with ``su - condor-submit``

2. This time, we'll use [workqueue](http://ccl.cse.nd.edu/software/manuals/workqueue.html) worker spawned on top of condor.  To do so we run

        condor_submit_workers --master-name cvmws16 2

 We use ``condor_q`` to wait for the workers to be scheduled and running.

3. Copy the makeflow steering file to a local directory and start it

        cp /cvmfs/cvmws16.cern.ch/hubs/airports.makeflow .
        makeflow -T wq -p 9123 -N cvmws16 airports.makeflow

This is a heavy computation and can take a while (several minutes).  You should have the resulting values in ``AIRPORTS``.

In a similar way, you can calculate the betweenness of the small world graph and use the ROOT macro /cvmfs/cvmws16.cern.ch/hubs/plot_betweeness.C to verify that the betweeness is Pareto distributed.
