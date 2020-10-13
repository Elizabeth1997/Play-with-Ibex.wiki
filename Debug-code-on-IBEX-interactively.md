The easiest way to do it is
`srun <options> --pty bash -l`
While options are the same options you use at the beginning of your batch script normally, after removing the `#SBATCH` directive.

For example, `srun --mem=300G --time=12:0:0 --pty bash -l` will allocate a CPU with 300G memory and the time limit is 12 hours.

Other useful commands:

1. You can get the other ID of the job using `scontrol show job <id>`

2. You can monitor how much GPU memory is being occupied `srun --jobid=<job_id> nvidia-smi`