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
| --mail-user=\<user\>  | mail notifications on job BEGIN, END and FAIL  |
| --mem=<size[units]>  | specify the real memory required per node  |
| --mem-per-cpu=<size[units]>  | Minimum memory required per allocated CPU  |