# HDFS: Hadoop distributed file system

HDFS is designed forstoring very large data files, running on clusters of commodity hardware, default block size is 64MB in Hadoop1 and 128MB in Hadoop2, default replication factor is 3.

Basic commands link: https://hadoop.apache.org/docs/r2.4.1/hadoop-project-dist/hadoop-common/FileSystemShell.html

**Hadoop v1 architecture:**
There are total 5 components in Hadoop 1.x architecture

1. Name Node (NN)
2. Data Node (DN)
3. Secondary Name Node (SNN)
4. Job Tracker (JT)
5. Task Tracker (TT)

Name Node, Data Node and Secondary Name Node are called as Storage components in Hadoop, whereas Job Tracker and Task Tracker are called as Processing components in Hadoop.
![](https://www.google.com/search?q=Hadoop1+architecture&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjtkb3F3szUAhXj34MKHRxQAw4Q_AUIDCgD&biw=1427&bih=651#imgrc=1E-bJ5Npf26ibM:)

**Name Node:**
* Decides how to store physical location of every file blocks in cluster.
* Manages meta data of the files stored in data nodes.
* Stores meta data in FSImage, EditLogs file in regular intervals.

**Data Node**  
* Stores the files in blocks.

**Secondary Name node**
* Acts as a backup for Name node.
* It stores the meta data information from Name node at regular interval as per checkpoint mechanism.
* When Name node goes down,Secondary Name node comes into picture and act as a temporary Name node, till Name node becomes active again. 

# MapReduce:
MapReduce is a Distributed Data Processing or Batch Processing Programming Model. Like HDFS, MapReduce component also uses Commodity Hardware to process “High Volume of Variety of Data at High Velocity Rate” in a reliable and fault-tolerant manner.

MapReduce component is again divided into two sub-components:

**Job Tracker**
1. Job Tracker resides in the same node as of Name Node.
2. It's job is to assign the task to the Task trackers
3. Schedules the MR jobs for Task trackers.
4. In case of Job failure, Job tracker decides about the rescheduling of the task on some other nodes.

**Task Tracker**
1. Executes the task assigned by Job tracker and sends the status of those tasks back to job tracker.

# Hadoop 1.x Architecture Description

1. Clients (one or more) submit their work to Hadoop System.
2. When Hadoop System receives a Client Request, first it is received by a Master Node.
3. Master Node’s MapReduce component “Job Tracker” is responsible for receiving Client Work and divides into manageable independent Tasks and assign them to Task Trackers.
4. Slave Node’s MapReduce component “Task Tracker” receives those Tasks from “Job Tracker” and perform those tasks by using MapReduce components.
5. Once all Task Trackers finished their job, Job Tracker takes those results and combines them into final result.
6. Finally Hadoop System will send that final result to the Client.

# Limitations of Hadoop 1.x architecture:

Hadoop 1.x has the following limitations:
1. It is only suitable for Batch Processing of Huge amount of Data, which is already in Hadoop System.
2. It is not suitable for Real-time Data Processing and data streaming.
3. It supports upto 4000 Nodes per Cluster.
4. It has a single component : JobTracker to perform many activities like Resource Management, Job Scheduling, Job Monitoring, Re-scheduling Jobs etc.
5. JobTracker is the single point of failure.
6. It supports only one Name Node and One Namespace per Cluster.
7. It runs only Map/Reduce jobs.
8. It follows Slots concept in HDFS to allocate Resources (Memory, RAM, CPU). It has static Map and Reduce Slots. That means once it assigns resources to Map/Reduce jobs, it cannot re-use them even though some slots are idle.
For Example:- Suppose, 10 Map and 10 Reduce Jobs are running with 10 + 10 Slots to perform a computation. All Map Jobs are doing their tasks but all Reduce jobs are idle. We cannot use these Idle jobs for other purpose.

# Hadoop2.x Architecture:

Addressing the limitations of the hadoop1.x, hadoop2.x is designed in a generic way so as to accommodate more than just Hadoop Mapreduce (MR V1) so that the hadoop cluster can also be used for spark, kafka, storm, and other distributed frameworks. Hadoop2.x is also referred to as as YARN – Yet Another Resource Negotiator OR MapReduce V2.
*Drawing parallel between Hadoop1.x and Hadoop2.x
 Job tracker is split into Resource Manager and Application Master
 Task Tracker is split into Node Manager and Containers

* Components of MR V2
* Resource Manager (one per cluster): It does the job of pure scheduling, i.e, identifying the resources across 
  the cluster and assigning them to the competing applications. It has two modules in it.
  Scheduler: This is pluggable and we can change it based on requirement like capacity scheduler or fairness scheduler etc
  Application Masters (plural): This is responsible for restarting the Application Master in case of its failure.

Note: Resource Manager failure itself can be handled with ZooKeeper.

* Application Master (one per application/job): This is responsible to negotiating resources with the Resource Manager and once it gets the resources (containers inside slave nodes), it talks to the Node Managers and get the tasks executed by tracking their status and progress. The major benefits this component brings to the architecture
1. Scalability: By splitting the resource management/scheduling from application life cycle management, the cluster can be scaled much more than MR V1.
2. Generic Architecture: By moving all the application specific runtime complexities into the Application Master, we will be able to launch any type of frameworks like Kafka, Storm, Spark, etc
Application Master also supports very generic resource model, like it can request very specific resources like amount of RAM requried, number of cores, etc

* Node Manager (one per Slave Node): This is responsible for launching containers inside the node with the amount of resources as specified by Application Master.YARN allows applications (AM) to launch any process (unlike only java in MR V1) with 
 command to launch as process within container.
 environment variables required for the process
local resources required prior to launch on that node (like any 3rd party jars etc)
security tokens (if any)
_Container_ (one/many per node): This is the lowest level slave node component used to process the data.
Hadoop 2.x/YARN/MR V2 Architecture

### Application Flow

1: Client submits job to the cluster which is received by the Resource Manager
2: Resource Manager (RM) launches the Application Master in one of the available containers 
3: On Application Master (AM), it registers itself with RM and then requests for the resources to run the job on cluster
4: RM responds to AM with  containers 
5: AM then asks Node Managers (NM) to launch the containers
6: Containers while running the job report back to the AM
7: While all this process is going on Client has direct communication with AM to get the status of the job
8: Once the job is complete, AM unregisters itself from the RM and thus making the container available for other jobs

# Differences between Hadoop1.x and Hadoop2.x

Sl No
Hadoop1                                                                Hadoop2
1
Supports MapReduce (MR) processing model only. Does not support non-MR tools
Allows to work in MR as well as other distributed computing models like Spark, Hama, Giraph, Message Passing Interface) MPI & HBase coprocessors.
2
MR does both processing and cluster-resource management.
YARN (Yet Another Resource Negotiator) does cluster resource management and processing is done using different processing models.
3
Has limited scaling of nodes. Limited to 4000 nodes per cluster
Has better scalability. Scalable up to 10000 nodes per cluster
4
Works on concepts of slots – slots can run either a Map task or a Reduce task only.
Works on concepts of containers. Using containers can run generic tasks.
5
A single Namenode to manage the entire namespace.
Multiple Namenode servers manage multiple namespaces.
6
Has Single-Point-of-Failure (SPOF) – because of single Namenode- and in the case of Namenode failure, needs manual intervention to overcome.
Has to feature to overcome SPOF with a standby Namenode and in the case of Namenode failure, it is configured for automatic recovery.
7
MR API is compatible with Hadoop1x. A program written in Hadoop1 executes in Hadoop1x without any additional files.
MR API requires additional files for a program written in Hadoop1x to execute in Hadoop2x.
8
Has a limitation to serve as a platform for event processing, streaming and real-time operations.
Can serve as a platform for a wide variety of data analytics-possible to run event processing, streaming and real-time operations.
9
A Namenode failure affects the stack.
The Hadoop stack – Hive, Pig, HBase etc. are all equipped to handle Namenode failure.
10
Does not support Microsoft Windows
Added support for Microsoft windows
Detail Description:

Now, let us see the above details on how Hadoop1 and Hadoop2 are different in brief.

