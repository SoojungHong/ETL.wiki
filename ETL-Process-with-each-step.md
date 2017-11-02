1. Extract data from multiple sources 
For simplicity, let's consider sales transaction files are stored in server as csv file 
Do. read each file

2. Transformation 
Option 1. Clean each csv file and create it as dataframe or suitable data format for parquet 
Option 2. Clean each csv file and move it (intermediate data format?) to HBase (Hadoop database)

3. Load into Apache Hadoop (more precisely HDFS)
