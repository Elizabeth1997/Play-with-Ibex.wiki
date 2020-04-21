SLURM SBATCH command options [https://slurm.schedmd.com/sbatch.html](https://slurm.schedmd.com/sbatch.html)
<br/>
You can also use `sbatch man` to check detailed options usages 
<br/>
[IBEX available GPUs nodes list](https://www.hpc.kaust.edu.sa/ibex/gpu_nodes).
<br/>
I usually use v100 GPU architecture, some information about this architecture shown below.  
<br/>
_Available GPU cards per node_: 4 or 8  
_Available number of nodes_: total **38** (**8** for 4 and **30** for 8)  
_GPU Memory (per card)_: 32 GB (the largest among all types of GPU architectures)  
<br/>
`#SBATCH --gres=gpu:v100:1` (1 indicates the number of GPU cards)
<br/>
`#SBATCH --mem=64G` constrains the allocation of CPU memory 
<br/>
A good starting place would be at least as much as the GPU memory they will use. For example: 2 x v100 GPUs would allocate at least `--mem=64G` for the CPUs, as suggested on IBEX website GPU page.  
<br/>
`--mem` (Specify the real memory required per node), `--mem-per-cpu` and `--mem-per-gpu` options are mutually exclusive, which means they are not allowed to occur simultaneously.

| Options  | Explanation  |
| :-------------: | :-------------: |
| -J, --job-name=\<jobname\> | specify a name for the job allocation |
| --array=\<list\> | e.g. --array=1-10 or 1,3,4,8 |
| --mail-user=\<user\>  | mail notifications on job BEGIN, END and FAIL  |
| --mem=<size[units]>  | specify the real memory required per node  |
| --gres=\<list\> | e.g. --gres=gpu:v100:1, specify GPUs, types and the amount |
| --cpus-per-task=\<ncpus\> | without this option, the controller will just try to allocate one processor per task|
| --mem-per-cpu=<size[units]>  | minimum memory required per allocated CPU  |

Linux commands `seff <job_id>` (**check the CPU time and memory usage information**)
<br/>
e.g. seff 10329613. The output is:

> Job ID: 10329613  
> Array Job ID: 10329613_3  
> Cluster: dragon  
> User/Group: xiongc/g-xiongc  
> State: RUNNING  
> Cores: 1  
> CPU Utilized: 00:00:00  
> CPU Efficiency: 0.00% of 00:52:15 core-walltime  
> Job Wall-clock time: 00:52:15  
> Memory Utilized: 0.00 MB (estimated maximum)  
> Memory Efficiency: 0.00% of 32.00 GB (32.00 GB/node)  
> WARNING: Efficiency statistics may be misleading for RUNNING jobs.


How to monitor CPUs/GPUs ultilizations using SLURM job script [Deep Learning On IBEX (17, 18 pages)](https://github.com/Elizabeth1997/Play-with-Ibex/blob/master/Deep%20Learning%20Best%20Practices.pdf)  
For examples of how to insert GPU monitoring into the jobs script see the example [job script](https://github.com/kaust-vislab/horovod-gpu-data-science-project/blob/master/bin/horovod-single-node-job.sbatch) and associated [README](https://github.com/kaust-vislab/horovod-gpu-data-science-project/blob/master/bin/README.md).  
[Job ID and environment variables](https://slurm.schedmd.com/job_array.html)  
`SLURM_ARRAY_JOB_ID` will be set to the first job ID of the array.  
`SLURM_ARRAY_TASK_ID` will be set to the job array index value.  
parse argument in python script, --no_of_layers $((SLURM_ARRAY_TASK_ID)) or ${SLURM_ARRAY_TASK_ID}