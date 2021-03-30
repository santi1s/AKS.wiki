[[_TOC_]]

# Summary
This is a guidance on how to analyse journalctl logs for OOM Killed containers due to memory resource limit 
 
# Triggering a OOM kill due to cgroup memory limits
You can easly simulate a OOM kill of a container by using the following steps: 

1. Create a deployment using the following yaml- this will spin a pod using ubuntu image with the stress tool installed

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: stress
spec:
  replicas: 1
  selector:
    matchLabels:
      app: stress
  template:
    metadata:
      labels:
        app: stress
    spec:
      containers:
      - name: stress
        image: ubuntu
        imagePullPolicy: IfNotPresent
        env:
        command: ["/bin/bash"]
        args: ["-c", "apt-get update; apt-get install stress -y;stress --vm 1 --vm-bytes 100M"]
        resources:
          limits: 
            memory: 123Mi
          requests:
            memory: 100Mi
```


2. Exec into the pod by running kubectl exec <pod-name> -it --/bin/bash and start a new stress process- you should see something like below


```
root@stress-5f5f959b74-j46r8:/# stress --vm 1 --vm-bytes 50M
stress: info: [286] dispatching hogs: 0 cpu, 0 io, 1 vm, 0 hdd
command terminated with exit code 137
```


3. Check journalctl and you will have the following logging

```
kernel: stress invoked oom-killer: gfp_mask=0xcc0(GFP_KERNEL), order=0, oom_score_adj=986
kernel: CPU: 0 PID: 13052 Comm: stress Not tainted 5.4.0-1040-azure #42~18.04.1-Ubuntu
..
kernel: Call Trace:
kernel:  dump_stack+0x57/0x75
kernel:  dump_header+0x4f/0x200
oom_kill_process+0xe6/0x120
out_of_memory+0x109/0x510
mem_cgroup_out_of_memory+0xbb/0xd0
kernel: memory: usage 125952kB, limit 125952kB, failcnt 2397
...
kernel: Tasks state (memory values in pages):
kernel: [  pid  ]   uid  tgid total_vm      rss pgtables_bytes swapents oom_score_adj name
kernel: [  10704]     0 10704      263        1    32768        0          -998 pause
kernel: [  10814]     0 10814      994      790    53248        0           986 bash
kernel: [  11206]     0 11206      964      256    45056        0           986 stress
kernel: [  11207]     0 11207    26565    20960   217088        0           986 stress
kernel: [  11596]     0 11596     1060      876    49152        0           986 bash
kernel: [  13051]     0 13051      964      239    45056        0           986 stress
kernel: [  13052]     0 13052    13765     9410   122880        0           986 stress
kernel: oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=b42eddec2d63226b8663045a3040c21f9d26a4cc82725dfe20fe56dbba6d3661,mems_allowed=0,oom_memcg=/kubepods/burstable/pod28211b2c-d5ac-4aa0-835d-d18612282892,task_memcg=/kubepods/burstable/pod28211b2c-d5ac-4aa0-835d-d18612282892/b42eddec2d63226b8663045a3040c21f9d26a4cc82725dfe20fe56dbba6d3661,task=stress,pid=11207,uid=0
kernel: Memory cgroup out of memory: Killed process 11207 (stress) total-vm:106260kB, anon-rss:83648kB, file-rss:192kB, shmem-rss:0kB, UID:0 pgtables:212kB oom_score_adj:986
kernel: oom_reaper: reaped process 11207 (stress), now anon-rss:0kB, file-rss:0kB, shmem-rss:0kB
kubelet[4980]: I0330 20:55:58.920771    4980 oom_watcher_linux.go:76] Got sys oom event: &{11207 stress 2021-03-30 20:55:58.549040953 +0000 UTC m=+855832.887056154 / /}
containerd[1430]: time="2021-03-30T20:55:59.140856774Z" level=info msg="shim reaped" id=b42eddec2d63226b8663045a3040c21f9d26a4cc82725dfe20fe56dbba6d3661
dockerd[4585]: time="2021-03-30T20:55:59.151697406Z" level=info msg="ignoring event" module=libcontainerd namespace=moby topic=/tasks/delete type="*events.TaskDelete"
kubelet[4980]: I0330 20:55:59.706739    4980 kubelet.go:1955] SyncLoop (PLEG): "stress-5f5f959b74-j46r8_default(28211b2c-d5ac-4aa0-835d-d18612282892)", event: &pleg.PodLifecycleEvent{ID:"28211b2c-d5ac-4aa0-835d-d18612282892", Type:"ContainerDied", Data:"b42eddec2d63226b8663045a3040c21f9d26a4cc82725dfe20fe56dbba6d3661"}
kubelet[4980]: I0330 20:55:59.707057    4980 topology_manager.go:219] [topologymanager] RemoveContainer - Container ID: b42eddec2d63226b8663045a3040c21f9d26a4cc82725dfe20fe56dbba6d3661
...
```


# Decoding the OOM kill logs

The 1st lines indicate the process name ( stress) that triggered the OOM kill and also it's PID<br>
Please note that this is the PID in the pid root namespace.
```
kernel: **stress** invoked oom-killer: gfp_mask=0xcc0(GFP_KERNEL), order=0, oom_score_adj=986                                                                      
kernel: CPU: 0 PID: **13052** Comm: stress Not tainted 5.4.0-1040-azure #42~18.04.1-Ubuntu
```
Please note that this is the PID in the pid root namespace<br>

You can check the mapping between the process(es) in the node and in the container by running the following in the node
```
# lsns | grep stress | grep pid
**4026533763** pid         3 31015 root            /bin/bash -c apt-get update; apt-get install stress -y; apt-get install htop -y;stress --vm 1 --vm-bytes 100M

# ps -e -o pidns,pid,args  | grep 4026533763 | grep -v grep
4026533763 31015 /bin/bash -c apt-get update; apt-get install stress -y; apt-get install htop -y;stress --vm 1 --vm-bytes 100M
4026533763 31382 stress --vm 1 --vm-bytes 100M
4026533763 31383 stress --vm 1 --vm-bytes 100M

# cat /proc/31382/status | grep NSpid
NSpid:  31382   270
```

The following lines indicate that this was a OOM kill due to OOM of the container
```
kernel:  oom_kill_process+0xe6/0x120                                                                                                                            
kernel:  out_of_memory+0x109/0x510                                                                                                                              
kernel:  **mem_cgroup_out_of_memory+0xbb/0xd0**  
```
The following line indicates the memory usage and limit of the container, in this case is 125952kB which divide by 1024 will give 123Mi

```
kernel: memory: usage 125952kB, limit 125952kB, failcnt 2397         
```

The following lines indicate the pod task status at the time of the OOM Kill:
Please note that the pause container has a oom_score_adjust of -998 so it is never killed by OOM

```
kernel: Tasks state (memory values in pages):                                                                                                                   
kernel: [  pid  ]   uid  tgid total_vm      rss pgtables_bytes swapents oom_score_adj name                                                                      
kernel: [  10704]     0 10704      263        1    32768        0          -998 pause                                                                           
kernel: [  10814]     0 10814      994      790    53248        0           986 bash                                                                            
kernel: [  11206]     0 11206      964      256    45056        0           986 stress                                                                          
kernel: [  11207]     0 11207    26565    20960   217088        0           986 stress                                                                          
kernel: [  11596]     0 11596     1060      876    49152        0           986 bash                                                                            
kernel: [  13051]     0 13051      964      239    45056        0           986 stress                                                                          
kernel: [  13052]     0 13052    13765     9410   122880        0           986 stress
```

The rss value is number of 4kB memory pages being used. If you sum the rss value of all tasks and multiply by 4kB you will get the memory usage of the tasks in the container at the time of the OOM kill.<br> In this example we have 130124 kB =  127,1 MiB > 123 MiB limit

The following lines indicate again that the OOM kill was triggered by OOM of the container cgroup, and also show that process with PID 11207 was the one choosen to be killed ( usually , and for the same oom_score_adj value the process with more memory consumption is the one chosen to be killed)
```
kernel: oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=**b42eddec2d63226b8663045a3040c21f9d26a4cc82725dfe20fe56dbba6d3661**,mems_allowed=0,oom_memcg=/kubepods/burstable/pod28211b2c-d5ac-4aa0-835d-d18612282892,task_memcg=/kubepods/burstable/pod28211b2c-d5ac-4aa0-835d-d18612282892/b42eddec2d63226b8663045a3040c21f9d26a4cc82725dfe20fe56dbba6d3661,task=stress,pid=11207,uid=0
kernel: Memory cgroup out of memory: Killed process 11207 (stress) total-vm:106260kB, anon-rss:83648kB, file-rss:192kB, shmem-rss:0kB, UID:0 pgtables:212kB oom_score_adj:986
```

The following lines show the kernel oom-kill being picked up by the kubelet and the container being removed by the PLEG<br>
Container ID is equal to the cpuset indicate in the kernel: oom-kill line from the previous section
```
kubelet[4980]: I0330 20:55:58.920771    4980 **oom_watcher_linux.go**:76] Got sys oom event: &{11207 stress 2021-03-30 20:55:58.549040953 +0000 UTC m=+855832.887056154 / /}
containerd[1430]: time="2021-03-30T20:55:59.140856774Z" level=info msg="shim reaped" id=**b42eddec2d63226b8663045a3040c21f9d26a4cc82725dfe20fe56dbba6d3661**
dockerd[4585]: time="2021-03-30T20:55:59.151697406Z" level=info msg="ignoring event" module=libcontainerd namespace=moby topic=/tasks/delete type="*events.TaskDelete"
kubelet[4980]: I0330 20:55:59.706739    4980 kubelet.go:1955] **SyncLoop (PLEG)**: "stress-5f5f959b74-j46r8_default(28211b2c-d5ac-4aa0-835d-d18612282892)", event: &pleg.PodLifecycleEvent{ID:"28211b2c-d5ac-4aa0-835d-d18612282892", Type:"**ContainerDied**", Data:"**b42eddec2d63226b8663045a3040c21f9d26a4cc82725dfe20fe56dbba6d3661**"}
kubelet[4980]: I0330 20:55:59.707057    4980 topology_manager.go:219] [**topologymanager**] **RemoveContainer** - Container ID: **b42eddec2d63226b8663045a3040c21f9d26a4cc82725dfe20fe56dbba6d3661**
```
