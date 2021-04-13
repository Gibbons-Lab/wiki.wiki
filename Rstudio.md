# Rstudio on moneta

`moneta` runs an Rstudio server you can access with your normal web browser. For that either be connected in the internal ISB network or via VPN and use the URL https://moneta.systemsbiology.net. You will be prompted for a username and password which will be the same ones you use to connect via SSH (the Linux ones). You can install any packages you need from within Rstudio.

## Troubleshooting

#### I only see the ISB website when going to https://moneta.systemsbiology.net

Make sure you are connected via VPN. If you are, clear your browser cache, reopen your browser and use the URL again.

### Weird package errors

unfortunately, there are some old packages lying around in non-writable directories. To fix this update them all into your own library with something like this:

```R
install.packages("BiocManager")
update.packages(ask=F, checkBuilt=T, repos=BiocManager::repositories())
```