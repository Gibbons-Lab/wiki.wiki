
To use [jupyter lab](https://jupyterlab.readthedocs.io) with slurm a few additional steps are required before launching: 

**1. Log into the slurm server**
```bash
ssh username@slurm-24
```

**2. Dynamically allocate the resources you think you may need**
```bash
salloc --time=01:00:00 --cpus-per-task=2 --mem=7G --partition=moneta
``` 

Here we specify that we want to use 2 cpus on moneta with 7G of memory for 1 hr  

**3. Activate the resource environment you have created**   

```bash
srun --pty bash
```

**3. Launch Jupyter!**

```bash
cd /proj/gibbons
conda activate your_env
jupyter lab --config=/proj/gibbons/software/config.py --port=80XX
```

Here we also navigate to a specific working directory and activate a conda environment to run Jupyter in, which is not necessary to launch but may be helpful.  

Your Jupyter session will end after the time specified and require you to repeat these steps to relaunch. You may want to run these commands in screen or tmux so that you can safely close your terminal session. 
