# Synopsis

* Install a new cvmfs repository
* Replicate an existing repository
* Access cvmfs repositories without root privileges

# Setting up a CernVM-FS Stratum 0 Source Server

In the following, we'll setup a "stratum 0" server. That is, a new repository with a new name and public key.  We'll do so in a vagrant virtual machine.  You can choose a distribution image you like best among

* Scientific Linux 6 (Vagrant name: ``bytepark/scientific-6.5-64``)
* CentOS 7 (Vagrant name: ``geerlingguy/centos7``)
* CernVM 4 (Vagrant name: ``cernvm/4-preview``)
* Fedora 23 (Vagrant name: ``fedora/23-cloud-base``)
* Ubuntu 16.04 (Vagrant name: ``ubuntu/xenial64``)

As a first step, create an empty directory and start the virtual machine of your choice

    mkdir $workspace
    vagrant init $vagrant_name
    vagrant up
    vagrant ssh

For here, we would like to install the ``vitetris`` software for you platform in a cvmfs repository ``ws16.cern.ch``.

## Task Details

Using the [CernVM-FS documentation](http://cvmfs.readthedocs.io/en/latest/), please

* Install the ``cvmfs-server`` package ready to create a stratum 0 repository
* Create a new ws16.cern.ch repository.  The repository should be owned by the current user (not by root).
* Install ``vitetris`` from [https://ecsft.cern.ch/dist/ws16/vitetris-0.57.tar.gz](https://ecsft.cern.ch/dist/ws16/vitetris-0.57.tar.gz) in ``/cvmfs/ws16.cern.ch/platforms/$you_platform``.  Note: you might need to install ``gcc`` and/or ``make`` to successfully compile it.
* Ensure that all sub directories of ``/cvmfs/ws16.cern.ch/platforms`` will become nested catalogs.
* Publish and tag the new file system snapshot as ``v0.57``.  Turn off cvmfs' auto tagging feature.
* Finally, check the repository health

## Supporting Information

For a cvmfs stratum 0 server, you need both the ``cvmfs-server`` and the ``cvmfs`` package.  You do **not** need to setup a full cvmfs client with ``cvmfs_config ...``.  The cvmfs server knows how to use the cvmfs client for its purposes.

On **SL 6**, use ``export LANG=`` to change the default language setting in this vagrant machine back to English.  In addition to the default yum repositories, add the EPEL repository with ``sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm``.  After you exchanged the stock kernel with the CernVM patched kernel, reboot the VM.

On **CentOS 7**, you need to exchange the default kernel for a vanilla long-term kernel.  Use the ``kernel-lt`` package from the [elrepo-kernel](http://www.elrepo.org) repository.  You should also remove the stock kernel from yum updates by adding ``exclude=kernel`` to ``/etc/yum.conf``.  Once installed, make the new kernel the default with ``sudo grub2-set-default 0`` and reboot.

On **CernVM 4**, you need to stop and disable autofs (which is enabled because CernVM is preconfigured to be a client).

On **Fedora**, you need to install the RPMs manually from https://cernvm.cern.ch/portal/filesystem/downloads, including the ``cvmfs-config`` package.

On **Ubuntu**, add ``ubuntu-xenial`` to the list of local hosts in /etc/hosts to make ``sudo`` happy.

# Replication of cvmws16.cern.ch

On the same server where the ``ws16.cern.ch`` repository is hosted, we are going to replicate the repository ``cvmws16.cern.ch`` that we prepared.  The Stratum 0 URL is

    http://cernvm-webfs.cern.ch/cvmfs/cvmws16.cern.ch

and the corresponding public key can be found under

    https://ecsft.cern.ch/dist/ws16/cvmws16.cern.ch.pub

## Task Details

Using the information above and the [CernVM-FS documentation](http://cvmfs.readthedocs.io/en/latest/), please

* Create a stratum 1 server for ``cvmws16.cern.ch``.  The repository should be owned by the current user (not by root).
* Use ``cvmfs_snapshot -a`` to pull the latest replica of this repository (and possibly others that you might set up later).
* Check the health of your new replica.

The stratum 1 server requires the WSGI apache module.  After installing, the apache server should be restarted.

# Access Software with Parrot/CernVM-FS

In the following, we will access vitetris on ``lxplus7.cern.ch`` (or another RHEL 7 compatible host where we are not root).  When we log in to the node, we realize that ``/cvmfs/cvmws16.cern.ch`` is not available.  

Download the latest version of parrot for RHEL 7 from [http://ccl.cse.nd.edu/software/downloadfiles.php](http://ccl.cse.nd.edu/software/downloadfiles.php).  Use the [CernVM documentation](http://cernvm.cern.ch/portal/filesystem/parrot) to open a bash and execute ``/cvmfs/cvmws16.cern.ch/platforms/centos7/bin/tetris``.

The HTTP proxy at CERN is ``http://ca-proxy.cern.ch:3128``.  If you are using another host where you don't know the cvmfs proxy, you can use ``DIRECT;`` instead (but please don't do it for a larger number of machines because you can overload the Stratum 1 hosts).

# Suggested Steps


## Suggested Steps

[https://github.com/cernvm/workshop16/blob/gh-pages/hands-on-cvmfs.txt](https://github.com/cernvm/workshop16/blob/gh-pages/hands-on-cvmfs.txt)
[https://github.com/cernvm/workshop16/blob/gh-pages/hands-on-parrot.txt](https://github.com/cernvm/workshop16/blob/gh-pages/hands-on-parrot.txt)

