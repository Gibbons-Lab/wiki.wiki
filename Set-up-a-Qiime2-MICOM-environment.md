<img src="https://raw.githubusercontent.com/micom-dev/q2-micom/master/docs/assets/logo.png" width="50%">

The steps here are very similar to the ones from the [official tutorial](https://github.com/micom-dev/q2-micom/blob/master/docs/README.md) with adjustments for our server.

## Installation

### Setup Qiime 2

You will need a Qiime 2 environment with version `2020.6` or higher ([how to install Qiime 2](https://docs.qiime2.org/2020.8/install/native/#install-qiime-2-within-a-conda-environment)). 

```bash
wget https://data.qiime2.org/distro/core/qiime2-2021.2-py36-linux-conda.yml
conda env create -n qiime2-2020.8 --file qiime2-2021.2-py36-linux-conda.yml
# OPTIONAL CLEANUP
rm qiime2-*-linux-conda.yml
```

Once installed, activate your Qiime 2 environment:

```bash
conda activate qiime2-2021.2
```

Install dependencies for `q2-micom` from conda:

```bash
conda install -c conda-forge -c \
    conda-forge cobra jinja2 scikit-learn jupyterlab
```

Install `q2-micom` (this will install `MICOM` as well).

```bash
pip install q2-micom
```

### Install CPLEX

Now install the CPLEX python package:

```bash
pip install /proj/gibbons/software/ibm/cplex/python/3.6/x86-64_linux
```

### Finish your installation

Once after the first install and every time you update `q2-micom`, run the following:

```bash
conda activate qiime2-2021.2  # or whatever you called your environment
qiime dev refresh-cache
```

You are now ready to run `q2-micom`!

## Model databases and diets

A selection of model databases can be found in `/proj/gibbons/refs/micom_dbs/`.

```text
-rw-rw-r-- 1 cdiener gibbons 9.7M 16.04.2020 18:10 agora103_family.qza
-rw-rw-r-- 1 cdiener gibbons  21M 16.04.2020 17:56 agora103_genus.qza
-rw-rw-r-- 1 cdiener gibbons  48M 16.04.2020 17:40 agora103_species.qza
lrwxrwxrwx 1 cdiener gibbons   37 20.04.2020 16:14 carveme_refseq84_family.qza -> embl_gems/carveme_refseq84_family.qza
lrwxrwxrwx 1 cdiener gibbons   36 20.04.2020 16:13 carveme_refseq84_genus.qza -> embl_gems/carveme_refseq84_genus.qza
lrwxrwxrwx 1 cdiener gibbons   38 20.04.2020 16:14 carveme_refseq84_species.qza -> embl_gems/carveme_refseq84_species.qza
-rw-rw-r-- 1 cdiener gibbons 7.1K 16.04.2020 19:22 western_diet_gut.qza
```

A selection of medias can be found in `/proj/gibbons/refs/micom_media/`.

```text
-rw-rw-r-- 1 cdiener gibbons 7956 26.03.2021 18:40 media/vmh_high_fat_low_carb_agora.qza
-rw-rw-r-- 1 cdiener gibbons 7585 26.03.2021 18:28 media/western_diet_gut_agora.qza
-rw-rw-r-- 1 cdiener gibbons 7894 26.03.2021 18:38 media/western_diet_gut_carveme.qza
```

You can now run everything listed in the [official tutorial](https://github.com/micom-dev/q2-micom/blob/master/docs/README.md). Additionally you can also run a jupyter lab instance from within the q2-micom environment to get access via your browser. See [[Running Jupyter Lab]] on how to do that.

## Updating q2-micom or MICOM

You can update q2-micom with:

```bash
conda activate qiime2-2021.2
pip install -U q2-micom
```

Similarly MICOM can be updated with:

```bash
conda activate qiime2-2021.2
pip install -U q2-micom
```