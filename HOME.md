# Supercomputing Tutorial Wiki

* [Slides](https://drive.google.com/file/d/0B9nxKNHtLPy2cUxEbXMxZjZ0eWM/view?usp=sharing)

# Links to Tool Documentations

* [RADICAL-Pilot](http://radicalpilot.readthedocs.org)
* [Hadoop](http://hadoop.apache.org)
* [Spark](http://spark.apache.org)

# Infrastructure

* Edge Node: `ssh <user>@sc15-aws.radical-cybertools.org`
* Juypterhub: <http://sc15-aws.radical-cybertools.org>
* Ambari: <http://ambari-aws.radical-cybertools.org:8080>
* YARN: <http://yarn-aws.radical-cybertools.org:8088>
* HDFS: <http://hdfs-aws.radical-cybertools.org:50070>

This tutorial is based on a set of [iPython notebooks](http://ipython.org/), which allows us to interactively create and execute code from the web browser. If you are not familiar with iPython notebooks, we recommend to take some time to familiarize yourself with iPython:

* Documentation: http://ipython.readthedocs.org/en/stable/overview.html



# Initial Setup and Checks

1. Log into edge node with your tutorial user:

        ssh <user>@sc15-aws.radical-cybertools.org

2. Test keyless login on Tutorial Edge Node:

        ssh localhost /bin/date

    This should work out of the box with the SSH key that has been automatically setup with your account. If it fails, you need to create a keyless login:

        ssh-keygen -t rsa
        cd .ssh
        cat id_rsa.pub >> authorized_keys
        chmod 700 ~/.ssh
        chmod 600 ~/.ssh/authorized_keys

3. Verify that there is a notebooks directory `~/notebooks` in your home folder!



# Exercises

Please walk through the Examples located in our Jupyter notebooks:

<http://sc15-aws.radical-cybertools.org>


![Login](https://github.com/radical-cybertools/supercomputing2015-tutorial/wiki/images/login.png)
