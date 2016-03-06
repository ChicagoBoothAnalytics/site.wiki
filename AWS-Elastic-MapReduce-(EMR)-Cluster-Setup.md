[__Elastic MapReduce__ (__EMR__)](https://aws.amazon.com/elasticmapreduce) is a large-scale distributed computing product of Amazon Web Services (AWS), built on open-source technologies such as __`Apache Hadoop`__ and __`Apache Spark`__.

If unaided, you'll find launching a cluster of servers with your favorite software installed involves a significant amount of suffering. Fortunately, your devoted Chicago Booth Analytics co-chairs have gone through hellfire to get this done for you, and you can now benefit from the fruits of our labor.

Follow the below instructions to launch your AWS EMR cluster.


# Install Supporting Software

1. Install [__`Git`__ and related version-control software](https://github.com/ChicagoBoothAnalytics/site/wiki/Git-%26-Git-related-version-control-software);

2. `Git`-clone Chicago Booth Analytics's [__`Software`__ GitHub repo](https://github.com/ChicagoBoothAnalytics/Software) down to a local folder on your machine;

3. Install [__`Anaconda Python` v2.7__ distribution](https://github.com/ChicagoBoothAnalytics/site/wiki/Anaconda-Python-Installation);

4. Install the [__AWS Command-Line Interface__](https://github.com/ChicagoBoothAnalytics/site/wiki/AWS-Command-Line-Interface-%28CLI%29-Installation);

5. Install the [__`dos2unix`__ line-ending-editing utility](https://github.com/ChicagoBoothAnalytics/site/wiki/dos2unix-line-ending-editing-utility).


# Register AWS Account & Set Up Supporting Infrastructure

Perform the following steps __one time only__:

1. __Register an AWS account__: if you have shopped with Amazon before _(if not yet, have you been away from Earth?)_, you are likely to be able to use the same account credentials to register with AWS;

2. __Create AWS Access Keys__: go here [__https://console.aws.amazon.com/iam/home#security_credential__] to create a new Access Key, which is a pair of "Access Key ID" and "Secret Access Key" strings; you are able to download a text file containing such string pairs for safekeeping;

3. __Configure your AWS command-line access with your access keys__: after you have installed the AWS Command-Line Interface mentioned above, open a new command-line terminal and run command __`aws configure`__; among various things, you'll be asked to specify the following:
    - __Access Key ID__: use the relevant field from the Access Key you've set up
    - __Secret Access Key__: use the relevant field from the Access Key you've set up
    - __Region__: enter __us-west-1__
    - __Default Output Format__: choose __json__

4. __Set up an `S3` storage bucket__: go to the [__AWS Simple Storage Service (AWS S3)__](https://console.aws.amazon.com/s3) console and __create a new storage "bucket" in the Northern California region__;
    - after your S3 bucket is created, enter it and create a folder named __zzzLogs__

5. __Set up an `EC2` key pair named "keypair"__: go to the [Northern California region for the Elastic Compute Cloud (EC2) service](https://us-west-1.console.aws.amazon.com/ec2/v2/#KeyPairs) and create a new security key pair named __"keypair"__; after the key pair is created, you'll be asked by AWS to download a file __`keypair.pem`__. Download it and keep it in a safe folder of your choice. Then __copy it and paste it into the folder `<path to your cloned Software folder>/AWS/EMR`__ on your machine;

6. __Create "Default Access Roles" for AWS EMR__:
    - Open a shell-script command-line terminal
        - ___Mac___: the default terminal;
        - ___Windows___: please use the __`Git Bash`__ terminal that ships with `Git` &ndash; don't use the Windows terminal;
    - Run command: __`aws emr create-default-roles`__

7. __Create an Inbound Rule to allow accessing the AWS EMR master server through the command-line__:
    - Visit the [__Northern California region for the Elastic Compute Cloud (EC2) service__ > __Security Groups__](https://us-west-1.console.aws.amazon.com/ec2/v2/home?region=us-west-1#SecurityGroups)
    - Find and click on the security group __`ElasticMapReduce-master`__
    - In the __Inbound__ tab underneath, click on __Edit__
    - Add the following inbound security rule, or make sure one such already exists:
        - Type: __SSH__
        - Protocol: __TCP__
        - Port Range: __22__
        - Source: __Anywhere__ (__0.0.0.0/0__)

# Bid for your AWS EMR Cluster 

You are now ready to bid for (i.e. request to rent an AWS EMR cluster).

- Open a shell-script command-line terminal
    - ___Mac___: the default terminal;
    - ___Windows___: please use the __`Git Bash`__ terminal that ships with `Git` &ndash; don't use the Windows terminal;

- Navigate to the folder __`<path to your cloned Software folder>/AWS/EMR`__ on your machine;

- Run the following command: __`sh create.sh`__ __`-b`__ `<Your-S3-Bucket-Name>` __`-m`__ `<Master-Server-Type>` __`-p`__ `<Hourly-Bid-Price-For-Master-Server>` __`-n`__ `<Number-Of-Worker-Servers>` __`-t`__ `<Worker-Server-Type>` __`-q`__ `<Hourly-Bid-Price-For-Each-Worker-Server>` __`-r`__ `"<any remarks>"`
    - ___Example 1___: to launch a typical cluster of 1 Master + 2 Workers at price $0.050/server/hour, we can run: `sh create.sh` `-b` __`<my-s3-bucket-in-cali>`__ `-m` __`m3.xlarge`__ `-p` __`0.050`__ `-n` __`2`__ `-t` __`m3.xlarge`__ `-q` __`0.050`__ `-r` __`"a normal cluster with M3.xLarge servers"`__
    - ___Example 2___: to launch a specialized cluster of 1 Master of type G2.2xLarge (one with an expensive Graphics Processing Unit) at price $0.100/hour + 6 normal Workers at price $0.050/server/hour, we can run: `sh create.sh` `-b` __`<my-s3-bucket-in-cali>`__ `-m` __`g2.2xlarge`__ `-p` __`0.100`__ `-n` __`6`__ `-t` __`m3.xlarge`__ `-q` __`0.050`__ `-r` __`"a large cluster with GPU-powered master server"`__

- you can then go to the [Northern California AWS EMR management console](us-west-1.console.aws.amazon.com/elasticmapreduce) to check the status of your cluster;

- note that you have to bid sufficiently high prices to get AWS to rent you the servers. If the management console shows your cluster status being "Provisioning" for more than 12 minutes, it is likely that your bid prices are too low. Terminate that cluster request and use the command-line to request for a new cluster at higher prices;
    - based on our experience, in the Northern California AWS region, we can get `M3.xLarge` servers for $0.031 &ndash; $0.052 / server / hour, and `G2.2xLarge` servers for $0.091 &ndash; $0.130 / server / hour.


# Connect to, and use, the AWS EMR cluster

When the AWS EMR cluster has passed the _"Provisioning"_ and _"Bootstrapping"_ states and entered the ___"Running"___ or the subsequent ___"Waiting"___ state &ndash; it usually takes at least __30 minutes__ to enter either of these 2 states &ndash; you can connect to the cluster and perform `Python` programming through a `Jupyter` notebook interface.

In the AWS EMR console, copy the "__Master public DNS__" (_e.g._, "ec2-54-183-23-201.us-west-1.compute.amazonaws.com"), and:
- run the following command in the same __`<path to your cloned Software folder>/AWS/EMR`__ folder through either the Mac command-line terminal, or the `Git Bash` command-line terminal on Windows: __`sh connect -d <Master-Public-DNS>`__
- when asked _"Are you sure you want to continue connecting (yes/no)?"_, accept by entering _"yes"_
- open a web browser and go to address: __`localhost:8133`__; this will allow you to program through a `Jupyter` notebook environment on the AWS EMR cluster;
- when you are done &ndash; and have downloaded you script files & notebooks down to your local computer for keeping! &ndash; go to the AWS EMR management console to terminate the cluster.
