### What is YCSB
YCSB is a benchmark tool originally created by Yahoo that we use to measure MongoDB's performance. This article goes through how to set up YCSB to run your own performance tests, as well as some common strategies and pitfalls when running performance tests.

#### Installation
Install Java and download the ycsb.zip attached to this page. When unzipped, the folder will contain the following content. 

1. `bin`, containing the ycsb binary
2. `params.txt`, containing sample YCSB parameters
3. `run_ycsb.sh`, containging a sample shell script to run ycsb
4. `workloads`, containing sample workloads from Yahoo

#### Strategies
Generally, YCSB is used for heavier performance and correctness testing that last at least and hour. We have alternative frameworks for micro-benchmarks

When running YCSB, it's best to combine with system data from `iostat` and data from mongod using `db.serverStatus()`. These data can then be parsed with the timeseries tool: https://github.com/10gen/support-tools/tree/master/timeseries

Here is a sample script that collects those data:
```
delay=1 # pick a number in seconds
~/bin.mongo/mongo --eval "while(true) {print(JSON.stringify(db.serverStatus())); sleep(1000*$delay)}" >ss_$1"_"$2.log &
iostat -k -t -x $delay >iostat_$1"_"$2.log &
~/ycsb/bin/ycsb run mongodb -s -P ~/ycsb/params.txt -threads $2 -p mongodb.url=localhost:27017 2>&1 | tee run_$1"_"$2.txt 
killall mongo iostat
```

#### Common pitfalls
1. Any number passed into YCSB cannot exceed MAX\_INT\_32
2. Make sure your run is long. Machines commonly have variable CPU frequencies (aka Turbo-boost) when there is enough thermal capacity. So earlier runs on a cooler CPU usually yields better than expected results if a workload is CPU bound. 
3. Try to run on dedicated hardware. If that is not possible, run on the same set of dedicated VMs. Performance of VMs of the same instance type can vary by more than 30%, possibly depending on the usage of other tenants. Spinning up a VM with dedicated tenancy mitigates this problem.