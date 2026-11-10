
To use [jupyter lab](https://jupyterlab.readthedocs.io) with slurm a few additional steps are required before launching as described in [Running Jupyter Lab](https://github.com/Gibbons-Lab/wiki/wiki/Running-Jupyter-Lab): 

**1. Log into the slurm server**
```bash
ssh username@slurm-24
```

**2. Dynamically allocate the resources you think you may need**
```bash
salloc --time=01:00:00 --cpus-per-task=2 --mem=7G --partition=moneta
``` 

Here we specify that we want to use 2 cpus on moneta with 7G of memory for 1 hr.  

**3. Activate the resource environment you have created**   

```bash
srun --pty bash
```

**3. Launch Jupyter!**

```bash
jupyter lab --config=/proj/gibbons/software/config.py --port=80XX
```

Your Jupyter session will end after the time specified and require you to repeat these steps to relaunch. Closing the terminal will also cause you to lose connection so you may want to run Jupyter with nohub. You can also use screen or tmux if preferred. 

```bash
nohup jupyter lab --config=/proj/gibbons/software/config.py --port=80XX > jupyter.log
```

Look at `jupyter.log` to get the login link and/or password.

```bash
less jupyter.log
```

You can exit by pressing `q`.

To use with screen, first start a fresh session

```bash
screen
```

Or resume a previous session.

```bash
screen -r <id>
```

Then run the commands to launch Jupyter. 

```bash
cd /proj/gibbons
conda activate my_env
jupyter lab --config=/proj/gibbons/software/config.py --port=80XX
```

Here we also navigate to specific working directory and activate a specific conda environment to run Jupyter in, which are not necessary but may be helpful. 

**4. Stop the jupyter server**

If you started the jupyter server with `nohup` and would like to manually kill it you can use:

```bash
killall jupyter
```

To kill a specific screen first get id. 

```bash
screen -r 
```

Then kill it. 

```bash
kill <id>
```
**5. Kill slurm job**

If you want to stop your slurm allocation before the specified time you can do so with the job ID

To get the ID associated with your salloc job

```bash
squeue -u $USER
```

Use the ID to cancel the job
```bash
scancel <jobid>
``` 
