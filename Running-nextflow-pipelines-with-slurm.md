To use [Nextflow](https://www.nextflow.io) with slurm a few additional steps are required before launching. Instead of running the pipeline directly on the login node, Nextflow is launched as a small slurm job (or inside a small interactive allocation). That job then submits every step of your pipeline (quality filtering, Kraken2, assembly, etc.) as its own slurm job and keeps track of them until everything has finished. See the [Nextflow slurm executor docs](https://www.nextflow.io/docs/latest/executor.html#slurm) for more background. The examples below use our metagenomics workflow `main.nf`, but everything except step 3 applies to any Nextflow pipeline.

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
main.nf  nextflow.config  run_nextflow_slurm.sh
```

- `nextflow.config` contains the generic slurm and conda settings. It works with any pipeline and you usually will not need to edit it.
- `run_nextflow_slurm.sh` starts Nextflow and sets up conda so that the individual steps can find your tools (see step 4).
- `main.nf` is the pipeline itself and is where the resources for each step are defined (see step 3).

**3. Specify the resources each step needs**

Each process in the `.nf` file asks for the resources it needs, so different steps can request different amounts.

```groovy
process megahit {
    cpus { Math.min(12, params.threads as int) }
    memory { 64.GB * task.attempt }
    time   { 24.h  * task.attempt }

    ...
}
```

Here we specify that each MEGAHIT job gets up to 12 cpus with 64G of memory for 24 hrs. Multiplying by `task.attempt` means that if slurm kills a job for running out of memory or time, Nextflow will automatically resubmit it with a larger request (up to 3 retries) instead of failing. Use `${task.cpus}` in the command itself so the tool uses the same number of threads that were allocated.

```groovy
megahit ... -t ${task.cpus}
```

These are the starting values in `main.nf` for the heavier steps (the rest need 1-2 cpus and a few GB):

| Step | cpus | memory | time |
|---|---|---|---|
| `preprocess` (fastp) | 4 | 8G | 4h |
| `kraken` | 8 | 100G | 6h |
| `megahit` | 12 | 64G | 24h |
| `cluster_proteins` | 6 | 64G | 12h |
| `annotate` (eggNOG) | 12 | 100G | 48h |

The number of cpus is capped by `--threads` (default 12). Memory is a starting guess that grows with each retry, so the MEGAHIT request goes 64G, 128G, 192G, 256G. MEGAHIT and MMseqs2 are given a limit based on the memory slurm allocated to the job, so they stay within it.

Check the size of the references so the memory request is large enough, for example:

```bash
du -sh /proj/gibbons/refs/kraken2_pluspf/hash.k2d
ls -lh /proj/gibbons/refs/eggnog/eggnog.db
```

Any process that does not set its own resources falls back to 1 cpu, 4G and 4 hrs.

**4. Launch the pipeline**

There are two ways to start it. Both use the same launcher script and give the same results. Use `sbatch` for long runs you want to leave alone, or `salloc` with `screen` if you want to watch Nextflow's live progress display.

*Option A: sbatch (runs in the background)*

You do not need `salloc` or `srun` here. Just submit the launcher with `sbatch` and give it your conda environment and partitions.

```bash
sbatch -p moneta run_nextflow_slurm.sh -e /path/to/conda_env \
       -t "fastp kraken2 bracken megahit prodigal salmon mmseqs emapper.py multiqc" \
       -q moneta,active \
       -- --data_dir /proj/gibbons/<your_project>/data --max_jobs 4
```

Here we start the Nextflow job on moneta and let the individual pipeline steps run on either moneta or active (see step 5). The options are:

| Option | What it does |
|---|---|
| `-s` | The pipeline script to run (default: `main.nf`, so it is not needed here). |
| `-e` | Conda environment with the tools your pipeline needs. Can be a name or a full path. Optional. |
| `-t` | Tools to check for in that environment. You only get a warning if one is missing. Optional. |
| `-q` | Partition(s) for the pipeline steps. Separate several with commas. Defaults to the partition the Nextflow job itself runs in. |
| `-a` | Slurm account for the pipeline steps, if your site requires one. Optional. |

Anything after the `--` is passed straight to the pipeline (for example `--data_dir`, which must contain a `fastq` folder, or `--single_end true`). The `--` is required before these arguments, and all of the launcher's own options must come before it. Run `bash run_nextflow_slurm.sh -h` to see all options.

The Nextflow job itself only needs a little (2 cpus, 8G and 7 days by default, set at the top of `run_nextflow_slurm.sh`) but it has to stay alive until the whole pipeline is done. You can change these when you submit if needed, for example if your pipeline will take longer than a week or you have hundreds of samples:

```bash
sbatch --time=14-00:00:00 --mem=16G -p moneta run_nextflow_slurm.sh ...
```

The time format is `days-hours:minutes:seconds` so `7-00:00:00` is 7 days. Check what the partition allows first.

```bash
sinfo -p moneta -o "%P %l"
```

Because the job is submitted with `sbatch` it runs in the background, so you can log out and don't need `nohup`, `screen` or `tmux`. The progress is written to a log file (see step 8).

*Option B: salloc + screen (live progress display)*

Nextflow shows a live progress display (which steps are running and how many samples are done) when it runs in a terminal. To see it, start a `screen` session first so the run survives if you disconnect.

```bash
screen
```

Inside the screen session, allocate a small amount of resources for the Nextflow process itself and open a shell on it.

```bash
salloc --time=7-00:00:00 --cpus-per-task=2 --mem=8G --partition=moneta
srun --pty bash
```

Then run the same launcher script, with the live display switched on.

```bash
NXF_ANSI_LOG=true bash run_nextflow_slurm.sh -e /path/to/conda_env -q moneta,active \
       -- --data_dir /proj/gibbons/<your_project>/data --max_jobs 4
```

Use the launcher rather than typing `nextflow run` yourself. It activates your conda environment and makes sure `conda` can be found by the jobs it submits. If you do want to run Nextflow by hand, activate the environment first (`conda activate <env>`) and leave out `--conda_env`, and add `--queue moneta,active --max_jobs 4`, because jobs inherit your activated environment.

Detach from the screen by pressing ctrl+A followed by ctrl+D. The pipeline keeps running. To check on it later, log into the same server and list or resume your sessions.

```bash
screen -ls
screen -r <screen_id>
```

Keep in mind that the allocation ends after the time you requested, and if it ends the pipeline stops (see step 8 to resume). The 2 cpus stay reserved for the whole run. Do not start the same pipeline twice from the same directory at the same time, because both runs would use the same cache.

**5. Limit how many resources you use**

By default Nextflow will submit as many jobs as slurm will take. To keep the pipeline from taking over the cluster, cap the number of jobs that can be in the queue at once with `--max_jobs`. The most cpus you can use at one time is roughly `--max_jobs` times the largest cpu request of any step. With a largest step of 12 cpus:

| `--max_jobs` | Worst case |
|---|---|
| 2 | 24 cpus |
| 3 | 36 cpus |
| 4 | 48 cpus |

In practice you will often use less since the other steps need fewer cpus, and jobs that are still waiting in the queue count towards the limit. If you forget the flag the default is 50, which is effectively no limit. The 2 cpus for the Nextflow job itself are on top of this.

Memory adds up too. Four Kraken2 jobs at once request 400G in total, so check what the nodes have (the third column is memory per node in MB).

```bash
sinfo -o "%P %D %c %m %l"
```

You can check how busy the partitions are before choosing. The columns show cpus that are allocated / idle / other / total.

```bash
sinfo -o "%P %C"
```

To let steps run on more than one partition, list them with `-q` as in step 4. Slurm starts each job wherever it can run first. Before doing this make sure the other partition can see your data, databases and conda environment.

```bash
srun -p active -n1 ls /proj/gibbons /path/to/conda_env
```

If that fails, jobs sent to that partition will fail too, so stick to moneta.

**6. Speed up the slow steps**

MEGAHIT and eggNOG are by far the slowest steps. These options make them faster without changing the results.

- **eggNOG database in memory.** `--eggnog_extra="--dbmem"` loads the annotation database into RAM instead of reading it from disk. This is on by default in `main.nf` and the annotation step requests 100G for it. Turn it off with `--eggnog_extra=""`.
- **Annotate in parallel.** `--annotate_chunk 200000` splits the clustered proteins into chunks of that many sequences and annotates them as separate jobs, then merges the tables. Aim for roughly 5-20 chunks. Each chunk loads the database, so memory use multiplies by the number of chunks running at the same time. It is off by default.
- **MEGAHIT on local disk.** `--megahit_scratch true` runs MEGAHIT on the node's local disk instead of the shared filesystem, which is faster for its many temporary files. Check that the nodes have enough free space first (`srun -p moneta df -h /tmp`). It is off by default.

For example:

```bash
sbatch -p moneta run_nextflow_slurm.sh -e /path/to/conda_env -q moneta \
       -- --max_jobs 4 --annotate_chunk 200000 --megahit_scratch true
```

**7. Monitor the run**

To see your jobs (the Nextflow job plus the steps it has submitted)

```bash
squeue -u $USER
```

To get a quick summary of how many jobs of each step are running or waiting (job names look like `nf-megahit_(<sample>)`)

```bash
squeue -u $USER -h -o "%j %T" | sed 's/_(.*//' | sort | uniq -c
```

If you started with `sbatch`, Nextflow writes its progress to a log file named after the job ID. You can follow it live and exit by pressing ctrl+C.

```bash
tail -f nf_head_<jobid>.log
```

With `main.nf` and the default taxonomic ranks, a run has about 9 jobs per sample plus about 10 for the final merging, clustering and annotation steps, which helps to judge how far along you are. If you started with `salloc` and `screen`, reattach to see the live display instead.

Reports with timings and resource usage for every step are written to the `nf_reports` folder when the run finishes (`report.html`, `timeline.html` and `trace.txt`).

To check how much memory and time a finished job actually used

```bash
sacct -j <jobid> --format=JobID,State,Elapsed,ReqMem,MaxRSS
```

Use this to tighten the resources in your `.nf` file for future runs.

**8. Resume after an interruption**

If the run stops for any reason (time limit, a failed step, a node going down, the allocation ending) fix the problem and run exactly the same command again, with `sbatch` or inside a new `salloc`.

```bash
sbatch -p moneta run_nextflow_slurm.sh -e /path/to/conda_env -q moneta,active \
       -- --data_dir /proj/gibbons/<your_project>/data --max_jobs 4
```

The launcher always runs Nextflow with `-resume`, so steps that already finished are not repeated. Do not delete the `work/` folder until you are sure all your outputs are complete. Several output folders (`preprocessed`, `kraken2`, `assembled`, `genes`) contain links to files in `work/`, so they break if it is deleted. You can change `--max_jobs` when resuming. Changing settings that alter a step's command, like the number of threads, will make those steps run again.

**9. Stop the pipeline**

To stop the pipeline early, cancel the Nextflow job (the `sbatch` job or the `salloc` job) using the job ID from `squeue`.

```bash
scancel <jobid>
```

Nextflow should cancel the steps it has submitted. Check with `squeue` afterwards and cancel any that are left over using their job IDs. If you are watching the live display, pressing ctrl+C once in the screen session also asks Nextflow to stop.

**Common problems**

- **Is the 8G in the launcher per cpu?** No. The `--mem=8G` in `run_nextflow_slurm.sh` is the total memory for the Nextflow job only. Each pipeline step gets the memory defined in its process in the `.nf` file.
- **`Unknown option: -q` (or `unexpected argument before '--'`).** The launcher's options must all come before the `--`. A backslash only continues a command when it is the very last character on the line, so a space after it (or a `\` in the middle of a line) breaks the command. Put the command on one line if in doubt.
- **A step ran out of memory or time.** Slurm kills the job and Nextflow retries it automatically with more memory and time as described in step 3. If it still fails after the last retry the pipeline stops. Raise the starting values in the `.nf` file and resubmit.
- **The pipeline stopped with an error.** Look at the end of `nf_head_<jobid>.log` and at `.nextflow.log` in your project folder, fix the problem and resubmit.
- **`conda: command not found` in a step.** Each step runs `conda` to activate your environment, so the `conda` program has to be on the `PATH` of the shell that launched Nextflow. The launcher script takes care of this. If you start Nextflow by hand, either activate your environment first and leave out `--conda_env`, or add conda's `condabin` folder to your `PATH`.
- **Retries stay pending.** Retried steps request more resources each time (MEGAHIT goes 64G, 128G, 192G, 256G and 24h, 48h, 72h, 96h), so make sure the larger requests fit on the nodes and within the partition time limit.
