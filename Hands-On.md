# CernVM and Clouds

## Synopsis

* Instantiate CernVM on Amazon EC2
* Run a distributed analysis job using a single master node and multiple worker nodes
* Process a master-worker workload in the cloud

## Preparation: A Local "Command & Control" CernVM

Amazon EC2 comes with a web interface and with a command line interface.  For this tutorial, you have got an Amazon EC2 user name (cvmws16-XX) as well as a password, an API access key, and a corresponding secret key.  This will be in the following ``$YourUserName``, ``$YourPassword``, ``$YourAccessKey``, ``$YourSecretKey``. The password is required for web login. The access key and the secret key are required for the command line interface.

The Amazon EC2 command line interface tools are installed in CernVM.  We will use a CernVM on the local laptop to start more virtual machines on Amazon EC2.  We want to start a master-worker setup, consisting of 1 makeflow master node and 2 makeflow worker nodes.

In order to start the local CernVM:

1. Install vagrant
2. Open a terminal on your laptop, create a new directory for this tutorial (``$TutorialHome``) and change to it
3. Download the CernVM vagrant image from http://cernvm.cern.ch/releases/production/cernvm-3.6.5.box
4. Run within the ``$TutorialHome`` directory:

        vagrant vagrant box add --name cernvm cernvm-3.6.5.box
        vagrant init cernvm
        vagrant up
        vagrant ssh

5. You are now inside the virtual machine as user ``vagrant``.  Change directory to /vagrant, which is ``$TutorialHome`` shared with your VM.

## Fleet on AWS