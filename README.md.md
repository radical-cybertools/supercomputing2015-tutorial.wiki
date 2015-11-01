# Supercomputing Tutorial Wiki

# Links to Tool Documentations

* [RADICAL-Pilot](http://radicalpilot.readthedocs.org)
* [Hadoop](http://hadoop.apache.org)
* [Spark](http://spark.apache.org)

# Infrastructure

* Edge Node: `$ssh <user>@sc15.radical-cybertools.org`
* Juyperhub: <http://sc15.radical-cybertools.org>
* Ambari: <http://ambari.radical-cybertools.org:8080>
* YARN: <http://yarn.radical-cybertools.org:8088>

# Initial Setup

1. Setup keyless login on radical-1 and to Stampede:

        ssh-keygen -t rsa
        cd .ssh
        cat id_rsa.pub >> authorized_keys
        chmod 700 ~/.ssh
        chmod 600 ~/.ssh/authorized_keys

2. Create `~/notebooks` directory in home folder:

        mkdir ~/notebooks/