# Documentation

* [JupyterHub](http://sc15.radical-cybertools.org)
* [Hadoop](http://hadoop.apache.org)
* [Spark](http://spark.apache.org)
* [RADICAL-Pilot](http://radicalpilot.readthedocs.org)


# Initial Setup

1. Setup keyless login on radical-1 and to Stampede:

        ssh-keygen -t rsa
        cd .ssh
        cat id_rsa.pub >> authorized_keys
        chmod 700 ~/.ssh
        chmod 600 ~/.ssh/authorized_keys

2. Create `~/notebooks` directory in home folder:

        mkdir ~/notebooks/