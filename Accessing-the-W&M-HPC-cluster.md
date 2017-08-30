First request an account on W&M High Performance Computer (HPC) cluster: http://www.wm.edu/offices/it/services/hpc/acctreq/index.php

This may take a few days to have activated, but once you have your account you can login to the cluster from any linux machine using ssh (see http://www.wm.edu/offices/it/services/hpc/using/access/index.php):

`ssh -X -Y username@stat.wm.edu`

From stat.wm.edu you can login to one of the HPC servers (eg. vortex)

`ssh -X -Y vortex.sciclone.wm.edu`

On a node like vortex you should be placed in your home directory /sciclone/home10/username/ where you can create directories, files, etc.  Some very useful tutorials can be found on the HPC’s webpage http://www.wm.edu/offices/it/services/hpc/using/tutorials/index.php

Once you're on a sciclone node you can follow the [README](https://github.com/jrstevenjlab/wm_gluex/blob/master/README.md) in this repository for instructions on setting up your environment.


***

**Note:** For Windows users, there are some helpful instructions from the JLab Computer Center ( https://cc.jlab.org/windows/X11onWindows) on how to run an X-server on your Windows PC, which provides the graphical interface with the HPC servers that is needed to view histograms in ROOT, etc.