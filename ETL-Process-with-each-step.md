1. Extract data from multiple sources 
(In Theory) 
Collect data from several source systems and in multiple file formats, such as files with CSV or XML. 
Also need to collect data from legacy system. Usually this is the most obstacle in getting an ETL solution off to the ground.

(In Practice) 
For simplicity, let's consider sales transaction files are stored in server as csv file. 
This csv files are extracted from legacy system.  

2. Transformation 
Option 1. Clean each csv file and create it as dataframe or suitable data format for parquet 
Option 2. Clean each csv file and move it (intermediate data format?) to HBase (Hadoop database)

3. Load into Apache Hadoop (more precisely HDFS)
