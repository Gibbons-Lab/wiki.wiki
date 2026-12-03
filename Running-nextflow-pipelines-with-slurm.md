To use [Nextflow](https://www.nextflow.io) with slurm a few additional steps are required before launching. Instead of running the pipeline directly on the login node, Nextflow is launched as a small slurm job. That job then submits every step of your pipeline (alignment, profiling, etc.) as its own slurm job and keeps track of them until everything has finished. See the [Nextflow slurm executor docs](https://www.nextflow.io/docs/latest/executor.html#slurm) for more background.

**1. Log into the slurm server**
```bash
ssh username@slurm-24
```

**2. Set up your project directory**

Your pipeline script (`.nf`), the `nextflow.config` and the launcher script `run_nextflow_slurm.sh` should all live in the same folder on shared storage (for example somewhere under `/proj/gibbons`) so that every compute node can see them. Nextflow will also create a `work/` folder here that holds intermediate files, so pick a location with plenty of space.

```bash
cd /proj/gibbons/<your_project>
ls
```

You should see something like:

```
metaphlan.nf  nextflow.config  run_nextflow_slurm.sh
```

- `nextflow.config` contains the generic slurm and conda settings. It works with any pipeline and you usually will not need to edit it.
- `run_nextflow_slurm.sh` launches Nextflow as a slurm job (see step 4).
- `metaphlan.nf` is the pipeline itself and is where the resources for each step are defined (see step 3).

**3. Specify the resources each step needs**

Each process in the `.nf` file asks for the resources it needs, so different steps can request different amounts.

```groovy
process metaphlan {
    cpus 12
    memory { 32.GB * task.attempt }
    time   { 12.h  * task.attempt }

    ...
}
```

Here we specify that each MetaPhlAn job gets 12 cpus with 32G of memory for 12 hrs. Multiplying by `task.attempt` means that if slurm kills a job for running out of memory or time, Nextflow will automatically resubmit it with a larger request (up to 3 retries) instead of failing. Use `${task.cpus}` in the command itself so the tool uses the same number of threads that were allocated.

```groovy
metaphlan ... --nproc ${task.cpus}
```

Any process that does not set its own resources falls back to 1 cpu, 4G and 4 hrs.

**4. Launch the pipeline**

You do not need `salloc` or `srun` here. Just submit the launcher with `sbatch` and give it your pipeline, conda environment and partitions.

```bash
sbatch -p moneta run_nextflow_slurm.sh -s metaphlan.nf -e /path/to/conda_env \
       -t "fastp metaphlan multiqc" -q moneta,active \
       -- --max_jobs 4
```

Here we start the Nextflow job on moneta and let the individual pipeline steps run on either moneta or active (see step 5). The options are:

| Option | What it does |
|---|---|
| `-s` | The pipeline script to run (default: `main.nf`). |
| `-e` | Conda environment with the tools your pipeline needs. Can be a name or a full path. Optional. |
| `-t` | Tools to check for in that environment, e.g. `"fastp metaphlan multiqc"`. You only get a warning if one is missing. Optional. |
| `-q` | Partition(s) for the pipeline steps. Separate several with commas. Defaults to the partition the Nextflow job itself runs in. |
| `-a` | Slurm account for the pipeline steps, if your site requires one. Optional. |

Anything after the `--` is passed straight to the pipeline (for example `--data_dir /proj/gibbons/data` or `--single_end true`). The `--` is required before these arguments. Run `bash run_nextflow_slurm.sh -h` to see all options.

The Nextflow job itself only needs a little (2 cpus, 8G and 7 days by default, set at the top of `run_nextflow_slurm.sh`) but it has to stay alive until the whole pipeline is done. You can change these when you submit if needed, for example if your pipeline will take longer than a week or you have hundreds of samples:

```bash
sbatch --time=14-00:00:00 --mem=16G -p moneta run_nextflow_slurm.sh ...
```

The time format is `days-hours:minutes:seconds` so `7-00:00:00` is 7 days. Check what the partition allows first.

```bash
sinfo -p moneta -o "%P %l"
```

Because the job is submitted with `sbatch` it runs in the background, so you can log out and don't need `nohup`, `screen` or `tmux`.

**5. Limit how many resources you use**

By default Nextflow will submit as many jobs as slurm will take. To keep the pipeline from taking over the cluster, cap the number of jobs that can be in the queue at once with `--max_jobs`. The most cpus you can use at one time is roughly `--max_jobs` times the largest cpu request of any step. With MetaPhlAn at 12 cpus:

| `--max_jobs` | Worst case |
|---|---|
| 2 | 24 cpus |
| 3 | 36 cpus |
| 4 | 48 cpus |

In practice you will often use less since the other steps need fewer cpus, and jobs that are still waiting in the queue count towards the limit. If you forget the flag the default is 50, which is effectively no limit.

You can check how busy the partitions are before choosing. The columns show cpus that are allocated / idle / other / total.

```bash
sinfo -o "%P %C"
```

To let steps run on more than one partition, list them with `-q` as in step 4. Slurm starts each job wherever it can run first. Before doing this make sure the other partition can see your data, databases and conda environment.

```bash
srun -p active -n1 ls /proj/gibbons
```

If that fails, jobs sent to that partition will fail too, so stick to moneta.

**6. Monitor the run**

To see your jobs (the Nextflow job plus the steps it has submitted)

```bash
squeue -u $USER
```

The Nextflow job writes its progress to a log file named after the job ID. You can follow it live and exit by pressing ctrl+C.

```bash
tail -f nf_head_<jobid>.log
```

Reports with timings and resource usage for every step are written to the `nf_reports` folder when the run finishes (`report.html`, `timeline.html` and `trace.txt`).

To check how much memory and time a finished job actually used

```bash
sacct -j <jobid> --format=JobID,State,Elapsed,ReqMem,MaxRSS
```

Use this to tighten the resources in your `.nf` file for future runs.

**7. Resume after an interruption**

If the run stops for any reason (time limit, a failed step, a node going down) fix the problem and submit exactly the same command again.

```bash
sbatch -p moneta run_nextflow_slurm.sh -s metaphlan.nf -e /path/to/conda_env \
       -t "fastp metaphlan multiqc" -q moneta,active \
       -- --max_jobs 4
```

The launcher always runs Nextflow with `-resume`, so steps that already finished are not repeated. Do not delete the `work/` folder until you are sure all your outputs are complete. You can change `--max_jobs` when resuming. Changing settings that alter a step's command, like the number of threads, will make those steps run again.

**8. Stop the pipeline**

To stop the pipeline early, cancel the Nextflow job using the job ID from `squeue`.

```bash
scancel <jobid>
```

Nextflow should cancel the steps it has submitted. Check with `squeue` afterwards and cancel any that are left over using their job IDs.

**Common problems**

- **Is the 8G in the launcher per cpu?** No. The `--mem=8G` in `run_nextflow_slurm.sh` is the total memory for the Nextflow job only. Each pipeline step gets the memory defined in its process in the `.nf` file.
- **A step ran out of memory or time.** Slurm kills the job and Nextflow retries it automatically with more memory and time as described in step 3. If it still fails after the last retry the pipeline stops. Raise the starting values in the `.nf` file and resubmit.
- **The pipeline stopped with an error.** Look at the end of `nf_head_<jobid>.log` and at `.nextflow.log` in your project folder, fix the problem and resubmit.
- **`conda: command not found` in a step.** Some clusters do not pass your environment on to jobs. Ask the admins or add a `module load` line through `process.beforeScript` in your config.
- **Retries stay pending.** Retried steps request more resources each time (MetaPhlAn goes 32G, 64G, 96G, 128G), so make sure the larger requests fit on the nodes and within the partition time limit.
