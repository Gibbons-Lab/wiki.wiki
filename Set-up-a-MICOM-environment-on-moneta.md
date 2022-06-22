<img src="https://github.com/micom-dev/micom/raw/main/docs/source/micom.png" width="50%">

We provide a custom conda environment file that will install MICOM and the CPLEX solver for you. After having completed the [new member setup](https://github.com/Gibbons-Lab/wiki/wiki/New-member-setup) simply run:

```bash
conda env create -f /proj/gibbons/software/micom.yml
```

You can activate and use the environment with:

```bash
conda activate micom
```

After activating the environment, you can launch a Jupyter instance running MICOM by following the [usual instructions](https://github.com/Gibbons-Lab/wiki/wiki/Running-Jupyter-Lab).