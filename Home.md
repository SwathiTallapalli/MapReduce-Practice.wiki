# Map Reduce
**Block:** Physical division of data to be stored in HDFS.
**Split:**It is the logical representation of data. It describes a unit of work that contains a single map task in a MapReduce program.
Difference between block and input split?
https://stackoverflow.com/questions/17727468/hadoop-input-split-size-vs-block-size

**Record Reader**:It communicates with the inputSplit and it converts the data into key value pairs suitable for reading by the Mapper. By default, it uses TextInputFormat for converting data into key value pair. RecordReader communicates with the inputsplit until the file reading is not completed.

**Map Reduce workflow:**

![data flow](http://cdn.data-flair.training/blogs/wp-content/uploads/Mapreduce-job-execution-flow.jpg)


Map reduce has 2 phases.

In Hadoop, MapReduce works by breaking the data processing into two phases:
1.Mapper: Map phase and Reduce phase. The map is the first phase of processing, where we specify all the complex logic/business rules/costly code. 
2. Reduce is the second phase of processing, where we specify light-weight processing like aggregation/summation.


## How to calculate number of mappers?

The number of map tasks in a program is handled by the total number of blocks of the input files. For maps, the right level of parallelism seems to be around 10-100 maps/node, although for cpu-light map tasks it has been set up to 300 maps. Since task setup takes some time, so it’s better if the maps take at least a minute to execute.

If we have a block size of 128 MB and we expect 10TB of input data, we will have 82,000 maps. Ultimately the number of maps is determined by the InputFormat.

Mapper= {(total data size)/ (input split size)}

Example- data size is 1 TB and input split size is 100 MB.

Mapper= (1000*1000)/100= 10,000

[Reference for Hadoop Mapreduce](http://data-flair.training/blogs/key-value-pairs-hadoop-mapreduce/)