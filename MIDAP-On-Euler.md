This page contains instructions how to run the pipeline on Euler and how to open Jupyter notebooks on Euler.
The script for running jupyter notebooks on Euler can be found in the following directory: `midap/euler`. However, note that using jupyter on Euler is for **testing only** and is
interactive. It is bad practice to leave jupyter notebooks running unattended.
<br/>
## MIDAP on Euler

### Access the pre-installed version (Eawag sharholders)

If you are part of the Eawag, you will have access to a maintaned and pre-installed version of midap on the cluster.
In order to activate it, simply log in to euler and use 

```
source /cluster/project/eawag/p07001/midap/midap-intern/euler/source_venv.sh
```
you will know if this was successfull if your command line changes to `(midap) username@euler-node`
**note:** if you are in the Eawag Ackermann group, but dont have access to the app, please inform the midap maintainer so we can add you to the group.

### Installation of the pipeline

**Please note:** If you are connecting from outside of the ETH network to the cluster, you first need to establish a VPN connection. Further instructions can be found here: [SciComp Wiki](https://scicomp.ethz.ch/wiki/Accessing_the_clusters#VPN).

1. Log into Euler with activated X11 forwarding: `ssh <username>@euler.ethz.ch`

2. Clone the repo and navigate to the directory containing the pipeline `cd midap`.

3. Navigate to the Euler directory in the repo `cd ./euler` and create the virtual environment

```
./create_venv.sh
```
At the end of script it will ask you if you want to add the source script to your `.bash_profile` if you choose to do 
so, you won't need to do it manually in the next step. It is recommended to choose this option, if you are using Euler only to run MIDAP.

4. Source the environment
**Please note:** This step only needs to be executed, if you did not choose to add the source script to your profile in the previous step! In case you added the source script to your profile, you can skip this step.
```
source source_venv.sh
```
If you did not choose to add the source script to your `.bash_profile` in the previous step 
then this step has to be **repeated everytime you log into Euler before starting the 
pipeline**. If you want this to happen automatically add the following line 
to your `$HOME/.bash_profile`:
```
source <path/to/your>/source_venv.sh
```
where you fill in the absolute path to your source file.

## Prepare config file for cluster run.

Start the pipeline on your local machine and set the parameters:

```
midap --prepare_config_cluster
```

During this run, only the parameters for a headless run of the pipeline are collected. For this reason, the pipeline does not start any analysis on your computer. 
A settings file for the headless mode will be added to the input folder and you can copy the entire folder to your euler scratch 

## Run prepared folder on cluster

Restart of the pipeline in headless mode (on euler):

```
#with a GPU
sbatch -G 1 --mem-per-cpu=16g --time=24:00:00 --wrap "midap --headless_cluster <path/to/your/folder>"

#with no GPU (i.e if you dont have access to GPU on euler)
sbatch --mem-per-cpu=16g --time=24:00:00 --wrap "midap --headless_cluster <path/to/your/folder>"
```
note, that the `--time` parameter sets the maximum time after which the job will be canceled. if you have a very intensive job, you may have to increase this. 
most cases, 24 hours should suffice

to check on the status you can use 

```
squeue
```

and for more details about one of the jobs

```
myjobs -j JOBID
```

after your run has finished, a log file will be added to the location from where you exectued the sbatch command with a the name `slurm-JOBID.out`. to view it use

```
cat slurm-JOBID.out1
```

## Run prepared folder in parallel mode on cluster

The euler cluster has the advantage, that many jobs can be started at the same time. This means, that instead of processing your data on position at a time, on euler all positions can be processed at the same time, each with its own job
for this, a script has been prepared that submitts all these jobs automatically

to run parallel processing use:

```
sh MIDAP/INSTALL/PATH/midap/euler/run_midap_folder_parallel.sh PATH/TO/JOB/FOLDER
```

for eawag shareholders (Ackermann group) the command will be:

```
sh /cluster/project/eawag/p07001/midap/midap-intern/euler/run_midap_folder_parallel.sh PATH/TO/JOB/FOLDER
```


## Copy data to Euler

Data has to be copied via the command line to the cluster. You can either copy single files:

```
scp your_file username@euler.ethz.ch:/cluster/scratch/username/<path/to/your/folder>
```

or folders:
```
scp -r your_folder username@euler.ethz.ch:/cluster/scratch/username/<path/to/your/folder>
```

**hint:** if you are in the ETH domain, your cluster directory will be `/cluster/scratch/username`, where `username` corresponds to your ETH login name
**hint:** for a nice data transfer GUI you can use https://www.globus.org/. There, you can sign up with your eth account, which will give you automatic access to euler. 
you will need to install https://www.globus.org/globus-connect-personal on your local computer to enable data transfer from and to it

More information can be found here: https://scicomp.ethz.ch/wiki/Storage_and_data_transfer
## Jupyter on Euler

For each step it is indicated if you should do this on your local machine [local] or on Euler [euler]. 

### 1. Passwordless Login [local]

In a first step you will need to set up passwordless login. Details for this procedure can be found on the [scicomp wiki](https://scicomp.ethz.ch/wiki/Accessing_the_clusters#How_to_use_keys_with_non-default_names). First you need to create an SSH key:

```
ssh-keygen -t ed25519 -f $HOME/.ssh/id_ed25519_euler
```

You can leave the passphrase emtpy by pressing Enter twice (even though, strictly speaking this is not recommended).

Then you copy the key to euler via:

```
ssh-copy-id -i ~/.ssh/id_ed25519_euler.pub <username>@euler.ethz.ch
```

where you replace `<username>` with you username on Euler.

Now you can change into your SSH directory and create a config file:

```
cd $HOME/.ssh
echo -e "Host euler\nHostName euler.ethz.ch\nUser <username>\nIdentityFile ~/.ssh/id_ed25519_euler" > config 
```

again replacing `<username>` with your actual username.

At this point the passwordless login should work, you can try it via

```
ssh <username>@euler.ethz.ch
```

### 2. Euler setup [euler]

Log into Euler as shown above. Then clone the repo and follow the installation [instructions above](#installation-of-the-pipeline). Once you have sourced `source_venv.sh`, there should be a `(midap)` on the line of the curser like this

```
(midap) [<username>@eu-....
```  

The next step is to register the Jupyter kernel of the virtual environment via

```
python -m ipykernel install --name midap --user
```

Now you need to configure the new software stack as default stack. Depending on the account creation this might already be the case and the command below will do nothing. To do this run

```
set_software_stack.sh new
```

**Optionally:**

Most likely, everything above happened in your `$HOME` directory. The storage there is permanent but small. If you want to be able to access your scratch directory later from the Jupyter notebook (please be aware that files there are deleted after 2-4 weeks automatically), you can do this by creating a symlink to your scratch. For this run

```
cd $HOME
ln -s $SCRATCH/ scratch
```

### 3. Jupyter Setup [local]

Finally, we can proceed to the jupyter setup. In the `euler` directory of the repo, open the `jnb_euler.config` file, it should look something like this:

```
JNB_USERNAME="<username>"   # ETH username for SSH connection to Euler
JNB_NUM_CPU=8               # Number of CPU cores to be used on the cluster
JNB_NUM_GPU=0               # Number of GPUs to be used on the cluster
JNB_RUN_TIME="04:00"        # Run time limit for the jupyter notebook in hours and minutes HH:MM
JNB_MEM_PER_CPU_CORE=2048   # Memory limit in MB per core
JNB_WAITING_INTERVAL=60     # Time interval to check if the job on the cluster already started
JNB_SSH_KEY_PATH=""         # Path to SSH key with non-standard name
JNB_SOFTWARE_STACK="new"    # Software stack to be used (old, new)
JNB_WORKING_DIR=""          # Working directory for the jupyter notebook
JNB_ENV="<path/to/your/env/midap>"  # Path to virtual environment
```

You **have to** replace `<username>` with your username and `<path/to/your/env/midap>` to the absolute path of the virtual environment that you created in the previous step. Per default, this will be located in the `euler` directory in the repo on Euler. Note that the path has to end in `midap`. Additionally, **you can change** the runtime, number of CPUs and memory. If you have GPU access, you can also increase the number of GPUs. The other parameters should be left to their defaults.

To start the jupyter notebook run:

```
./start_jupyter_nb.sh -c jnb_euler.config
```

This will automatically log into Euler and create a job for you. Then it will check if the job started in a regular interval (60 seconds per default). Once the job starts, it will create an ssh-tunnel to Euler to connect to Jupyter. The output should look something like this:

```
Receiving ip, port and token from jupyter notebook
Remote IP address: 10.205.176.185
Remote port: 8888
Jupyter token: 58d83de3d3f566532d790256a30d375e8b1b934a9afb0592
Determining free port on local computer
Using local port: 64184
Setting up SSH tunnel for connecting the browser to the jupyter notebook
Starting browser and connecting it to jupyter notebook
Connecting to url http://localhost:64184/?token=58d83de3d3f566532d790256a30d375e8b1b934a9afb0592
```

Copy the link after `Connecting to url ` into a browser window and you should see the standard jupyter environment. If you accidentally closed the terminal, you also find the link in the `reconnect_info` file, if the job on Euler is still running, it should reconnect you. 
