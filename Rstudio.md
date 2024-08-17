# Rstudio on moneta

`moneta` runs an Rstudio server you can access with your normal web browser. For that either be connected in the internal ISB network or via VPN and use the URL https://moneta.systemsbiology.net. You will be prompted for a username and password which will be the same ones you use to connect via SSH (the Linux ones). You can install any packages you need from within Rstudio.

## Troubleshooting

#### I only see the ISB website when going to https://moneta.systemsbiology.net

Make sure you are connected via VPN. If you are, clear your browser cache, reopen your browser and use the URL again.

### Errors on import regarding missing libaries (can't load *.so)

This may happen if the underlying operating of the server was updated. You can reinstall all currently installed R packages by runnning
`/proj/gibbons/software/bootstrap_r_packages.sh` in the terminal. This may take a while and will not cover packages installed via Github or non-standard repositories.

### Some notes from Alyssa (August 2024): the above shell script no longer works because what was formerly in `/proj/gibbons/software/arivale-data-interface/Rpkg` got moved to `/proj/gibbons/software/arivale-data-interface/Rpkg/arivale.data.interface`. I'll try to fix this later, but if you need to update R packages, you can open up the shell script and copy the commands, then run them in your R terminal, fixing the path on the last one.

Fixing that also did not fix my issues installing packages like dplyr and radEmu. This was apparently because hidden "locked folders" from failed package installations were interfering. I was able to fix the problem by adding arguments to install:

`install.packages("Rcpp", dependencies = TRUE, INSTALL_opts = '--no-lock')`