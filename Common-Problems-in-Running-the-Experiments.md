## Jobs are kept held without in the first place.
ems Service has stopped on the submit node.
```
condor_q
sudo systemctrl status ems.service
sudo systemctrl start ems.service
```

## Worker nodes are running, but are not shown in the list.
condor service has stopped on the worker nodes.
```
condor_status
sudo systemctrl status condor.service
sudo systemctrl start condor.service
```

## Jobs are kept held or idle after running for a short while.
Low disk space on the machines (Usually NAIST and COMET Nodes).
```
condor_q -analyze <job_ID>
```

## A small number of jobs are held without a clear reason.
Some random problem may have occurred.
```
condor_rm all
```