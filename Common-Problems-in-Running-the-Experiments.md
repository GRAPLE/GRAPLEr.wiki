## Jobs are kept held without in the first place.

**Possible Reason:** ems Service has stopped on the submit node.

**Possible Solution:** Start ems service.

```
condor_q
sudo systemctrl status ems.service
sudo systemctrl start ems.service
```

## Worker nodes are running, but are not shown in the list.

**Possible Reason:** condor service has stopped on the worker nodes.

**Possible Solution:** Start condor service.

```
condor_status
sudo systemctrl status condor.service
sudo systemctrl start condor.service
```

## Jobs are kept held or idle after running for a short while.

**Possible Reason:** Low disk space on the machines (Usually NAIST and COMET Nodes).

**Possible Solution:** Add more nodes with higher available disk space or wait for the current busy nodes to finish their jobs and get new jobs.

```
condor_q -analyze <job_ID>
```

## A small number of jobs are held without a clear reason.

**Possible Reason:** Some random problem may have occurred.

**Possible Solution:** Release all the held jobs and wait for them to get started again.

```
condor_release -all
```

## INTERNAL SERVER ERROR after Running the Experiment

**Possible Reason:** Submit node is out of disk space.

**Possible Solution:** Delete old experiments and results from the disk to free up some space.

## Something went wrong with a specific experiment that can't be handled?

**Possible Solution:** Delete the experiment from MongoDB.

```
mongo
> use grapleDB
> db.grapleColl.find()
> db.grapleColl.deleteOne({"key" : "<Experiment_Fingerprint>"})
```

## Invalid job_desc file

`job_desc` file contains error, probably syntax error, or the number of simulations is larger than the maximum limit, which is currently 100,000 simulations.