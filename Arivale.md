# Arivale

In order to work with data from Arivale you will need the following:

1. sign the Non-Disclosure Agreement for Arivale
2. Get a SSH key and user account for the research server from John Earls
3. Start a research docker container on the server for you

Steps 2 and 3 can be done by almost any member of the Arivale research group
so let us know if you would like help 😄 

## Connecting to the server

You need to connect via SSH. SSH is always available on Mac and Linux but you will
need to install a client on Windows (for instance [Putty](https://www.putty.org/)).

To connect to the Arivale server you *have to be in the internal ISB network*.

Copy the SSH key you received to the `.ssh` directory in your home directory 
(`/Users/your_name` on Mac). Now you can connect with ssh by opening a Terminal
and using:

```bash
ssh -i .ssh/YOUR_KEY USER@interactive01.hoodpriceanalytics.com
```

`YOUR_KEY` is the file you received (usually `*.arivale`) and `USER` is your username
for the server.    

## Getting around the server

All analysis of Arivale data has to happen on the server. Data should never leave the 
server. How that works is that you will start a docker research container on the
server which will give you access to Jupyter via your browser. You can then run all
analyses directly on the server. Get in contact if you need more than the resources
currently provided.

On the server there two locations that are potentially important:

**~/notebooks**

This is your personal folder of research notebooks. It includes some tutorial notebooks
and this is where your notebooks get saved to in the research container (default location).

**/home/cache/libs/docker-research/scripts/notebooks**

You can change into this directory via the command line using

```bash
cd /home/cache/libs/docker-research/scripts/notebooks
```

This folder contains the scripts to start, stop and restart your research notebook. To spin
up a notebook for the *first time ever* use:

```bash
cd /home/cache/libs/docker-research/scripts/notebooks
./start-analytics.sh
```

You can check if everything went fine by running:

```bash
docker ps
```

This should show you a list of all running notebooks and there should be one with 
your name now.

If you ever started a notebook you can **restart** it with:

 ```bash
cd /home/cache/libs/docker-research/scripts/notebooks
./restart-analytics.sh
```

There is also a `stop-analytics.sh` in case you don't want to continue 
working on Arivale data for a while.

Your intermediate data is never lost and always stored in `~/notebooks`.

## Using the Arivale Notebook

After you have started your container you can access the notebook from 
*within internal ISB network* by connecting to

https://interactive01.hoodpriceanalytics.com:PORT

Where `PORT` is the port you received from John (usually a three digit number).

The default password is `research1`. 