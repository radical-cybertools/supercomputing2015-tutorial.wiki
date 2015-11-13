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

# Initial Setup

1. Log into edge node with your tutorial user:

        ssh <user>@sc15-aws.radical-cybertools.org

2. Test keyless login on Tutorial Edge Node:

        ssh localhost /bin/date

    If it fails, you need to create a keyless login:

        ssh-keygen -t rsa
        cd .ssh
        cat id_rsa.pub >> authorized_keys
        chmod 700 ~/.ssh
        chmod 600 ~/.ssh/authorized_keys

3. Create `~/notebooks` directory in home folder:

        mkdir ~/notebooks/

4. Checkout tutorial source code:

        cd ~/notebooks/
        git clone https://github.com/radical-cybertools/supercomputing2015-tutorial.git

# Exercises

Please walk through the Examples located in our Jupyter notebooks:

<http://sc15-aws.radical-cybertools.org>




