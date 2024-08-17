# Rstudio on moneta

`moneta` runs an Rstudio server you can access with your normal web browser. For that either be connected in the internal ISB network or via VPN and use the URL https://moneta.systemsbiology.net. You will be prompted for a username and password which will be the same ones you use to connect via SSH (the Linux ones). You can install any packages you need from within Rstudio.

## Troubleshooting

#### I only see the ISB website when going to https://moneta.systemsbiology.net

Make sure you are connected via VPN. If you are, clear your browser cache, reopen your browser and use the URL again.

### Errors on import regarding missing libaries (can't load *.so)

This may happen if the underlying operating of the server was updated. You can reinstall all currently installed R packages by runnning
`/proj/gibbons/software/bootstrap_r_packages.sh` in the terminal. This may take a while and will not cover packages installed via Github or non-standard repositories.

### Still having errors on package import? 

Try adding the argument `--no-lock`, like so:
`install.packages("dplyr", dependencies = TRUE, INSTALL_opts = '--no-lock')`

Apparently, hidden "locked folders" from previous failed package installations can interfere when you try to install more packages.