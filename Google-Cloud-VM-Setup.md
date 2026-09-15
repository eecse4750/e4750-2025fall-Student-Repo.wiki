# Setting up a VM for PyCUDA & PyOpenCL Development on Google Cloud

## [About the Google Cloud  Platform](https://cloud.google.com/docs/overview)

The GCP platform provides several services for remote compute, storage and networking, with a particular focus on machine learning and big data. For this course, you will be using the Compute Engine service to create Virtual Machine (VM) instances, and will be executing all your assignments and projects on these VM instances. 


In case you run out of the free credits, the course can accommodate student requests for additional Cloud credits through coupons. Please be mindful of coupon usage. The availability is limited for Fall 2026.


### Reminder: Turn off(stop) your VM when you are not using the instance. 
Since GCP is billed hourly, in order to save credits for use throughout the semester, please turn off your VM when you don't use it. 
You can spin the VM back on when you use it next time (note that the external IP address may change).

## Step-1: Set up Google Cloud and GPU Quotas

### 1. Google Cloud SDK Setup

First, you must make sure you have the Google Cloud SDK installed on your system. For Debian based distros (like Ubuntu), [follow this tutorial](https://cloud.google.com/sdk/docs/quickstart-debian-ubuntu). If you are trying this on Windows, follow [this tutorial.](https://cloud.google.com/sdk/docs/quickstart-windows) Mac users can follow [this quickstart guide](https://cloud.google.com/sdk/docs/quickstart-macos).

Once you have successfully installed and setup the Google Cloud SDK and initialized the desired settings and project, proceed as outlined below.

### 2. Redeem the GCP coupon, enable Compute Engine API and Request GPU Quotas

**[IMPORTANT - NEW FOR 2026]** Columbia has disabled the use of External IPs (and restricted internet access) for GCP projects inside the Columbia organization. If you set up GCP with your Columbia account (LionMail / `UNI@columbia.edu`), you will **not** be able to reach your Jupyter server through `http://<ExternalIP>:9999` as described later in this guide. Therefore, **use your PERSONAL Google account (e.g. a Gmail address) for everything in this guide - DO NOT USE `UNI@columbia.edu`.**

Click on this link to [redeem your Coupon](https://console.cloud.google.com/education). Fill in your name and your **personal** email address ${\color{red}\textbf{(REDEEM ONLY WITH YOUR PERSONAL EMAIL - NOT YOUR COLUMBIA LIONMAIL)}}$, and make sure you are logged in to GCP with that same personal account (check the account icon at the top right of the console). Your coupon is tied to a single account, so always sign in with the same personal account for the rest of the semester.

![coupon redemption](images/cloud_coupon_redemption.png)

If you accidentally redeem the coupon with your Columbia account, your VM will have no External IP and no internet access. You will have to set up a **Cloud Router and Cloud NAT** for your VM's VPC network (Network Services -> Cloud NAT -> Create) so that the VM can reach the internet for the `apt`/`wget`/`pip` installation steps below. Note that NAT only provides outbound access; to open Jupyter in your browser you will still need to SSH with port forwarding (`gcloud compute ssh <INSTANCE> --project=<PROJECT> --zone=<ZONE> --tunnel-through-iap -- -L 9999:localhost:9999`) and use `http://localhost:9999` instead of the External IP.

This should lead you to setup a billing account, it should be called *Billing Account for education*. Renaming of this billing account by clicking on this button and rename it to something distinctive. ![renaming your billing account](images/new/renaming_billing_account.png)


<!-- ![activate](images/activate_gcp.png) -->


Once you've done so, go to the console page and click on the project manager dropdown menu and create a new project, name it uniquely to your liking. If you are using the course coupons, make sure you choose the billing account associated with E4750(the one you renamed earlier) as the billing account for this project. 

![new Project](images/new/init_a_new_project.png)

Then, nagivate to the side pane and look for the `Compute Engine`. Click here to enable the API for your new project.

<!-- ![enableCompute](images/enabling_compute.png) -->
![enableCompute](images/new/compute_engine_enable.png)

This will enable the Compute Engine API for your account. It might take a few minutes for this change to take effect. You can keep track of this from the notification bell on the top right of the screen. 

Next, navigate to IAM & Admin > Quotas.
<!-- ![gotoquotas](images/goto_quotas.png)-->
![gotoquotas](images/new/select_IAM_Admin_Groups.png)

Search for gpu quotas and click on `Compute Engine API: GPUs (all regions)` from the quota list. You can use the fiters shown in the figure below to identify the right option.

![finggpuallregions](images/new/gpu_all_regions_set_value.png) 


Then, click Edit Quota - seen on clicking the three dots to the right of GPU (all regions). 
You will now be prompted to enter a new value for the quota. You may enter 1 and add the description shown below. The quota increase request is ideally processed within a few minutes (Unless a value >> 1 is input).

![quotachange](images/new/request_quota.png)

You will be prompted next to enter your contact information. Use the same personal email address that you used to redeem the coupon.

## Step-2: Creating the VM 

### 1. Setting up a project

You created a project in the earlier stage. Ensure that it is attched to the right billing account.


Example image of how a general associated billing account should look like is shown below.

![billingsetup](images/new/select_billing_setup_project.png)

### 2. Configure VM resources

Go to your Google Cloud Console and look for the Compute Engine in the side pane, and click on VM instances as shown.

![navGCE](images/new/select_compute_engine_api_for_vm.png)

Click on Create Instance on the banner.

* You may choose any name you want to; an example is shown.
* Select any region(e.g. `us-east1`) and any zone (e.g. `us-east1-c`). Note that this stage might prove to be non trivial as finding a region that has an availability of the right compute resources (NVIDIA T4 GPU) can take a few trials, and that some region-zone combination might not have a GPU, please be patient and try multiple times.

* For uniformity in assignments, make sure you choose the same processor and GPU configurations. You may choose other options if you are using this tutorial to create a VM for a personal project - but keep in mind that the running costs will rise with some configurations. Keep an eye on the estimate on the far right of the page. 

![cpuVM](images/new/machine_configuration_gcp.png)

**Do not click on the create button, navigate to the left side of the tab and click on OS and Storage.

### 3. Choosing a boot image

Choose the boot image as shown. Ubuntu 22.04 LTS x86 image is used.

![imageVM](images/new/boot_image_config.png)

Then click on the *Networking* tab on the left

Ensure that you enable the two checkboxes for network access:
* Allow HTTP traffic
* Allow HTTPS traffic

![firewall](images/new/firewall_access_vm_setup.png)

Click **Create**. Bear in mind, as soon as GCP is done creating your image, it will boot and start running. If you do not plan to interact with it after reaching this stage, *make sure you stop the instance, **or you will continue to be billed for the resources it uses.***

### 4. Setting up a firewall rule

To use environments like jupyter, you need to add firewall rules that will let you access services run on certain ports. 
* In GCP, got to 'VPC network -> Firewall'
* Create a firewall rule with any name you want, with the below configuration
  
![firewallrule](images/new/firewall_rule.png) 

### 5. Additional Steps (Optional) - Backup Options
Sometimes you will finish setting a VM in a specific region, but when you need to access it you won't find resources in that regions. This will force you to try set up another VM in different regions. Performing the previous installation steps, while straightforward, consumes a bit of your time. This can be easily avoided if you create snapshots of you boot image. 

The instructions to do so are available here : https://cloud.google.com/compute/docs/disks/create-snapshots

What this will let you do is while you are creating a new VM, you can select this specific snapshot image instead of the standard Ubuntu image like you did earlier. To do this, you can go to the snapshots tab - next to the public images tab where the ubuntu image is selected. Once you select this snapshot as the source of you boot disk, you won't need to install dependencies again! Your jupyter setup (as shown below), github setup, will all be included by default, as you are creating a copy of your complete VM boot disk.


## Step-2: Installing the CUDA toolkit

Once the VM has been created and it starts running, you can move to this stage. Click the ssh button that can be seen next to the running vm on the instances page. This will open a terminal that will let you interact with the ubuntu virtual machine that you created. Feel free to experiment with the terminal using any linux commands that you are aware of.

The installation of the cuda toolkit including the nvidia cuda driver and profiling tools can be done by following these steps:

```bash
#0. (Build system essentials - contains requirements essential to install cuda toolkit)
sudo apt update
sudo apt install build-essential dkms

#1. (Make sure the GCC compiler for the linux kernel matches the gcc version installed, if not, install and configure another version of gcc)
gcc --version # This shows the current gcc installed in the system, should show a string like this: gcc (Ubuntu 12.3.0-1ubuntu1~22.04.2) **12.3.0**, where 12.3.0 is the current gcc version installed.
cat /proc/version # This shows the kernel info like "Linux version 6.8.0-1036-gcp (buildd@lcy02-amd64-054) (x86_64-linux-gnu-gcc-12 (Ubuntu 12.3.0-1ubuntu1~22.04) 12.3.0, GNU ld (GNU Binutils for Ubuntu) 2.38) #38~22.04.1-Ubuntu SMP Thu Aug 14 01:19:18 UTC 2025" , where 12.3.0 is the gcc version used to compile the system's linux kernel

# If the two version has any mismatch, re-configure the gcc installed in the system to align with the version showed with the kernel.
sudo apt-get install gcc-12 # if the kernel is built with gcc version 12
sudo apt-get install g++-12 
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-12 12  # if the kernel is built with gcc version 12

#2. (This will download the toolkit installer run file)
wget https://developer.download.nvidia.com/compute/cuda/12.6.1/local_installers/cuda_12.6.1_560.35.03_linux.run

#3. (Run the installer)
sudo sh cuda_12.6.1_560.35.03_linux.run
# When prompted, type accept, then arrow-key down to install and hit enter...
# This might fail initially (mostly will not), but should work after a few trials (RERUN the installer). 

#4. (Verify Installation)
# Run this command to check if the driver has been installed correctly. If there is an error, repeat the installation (rerun the installer).
nvidia-smi

#5. (Add cuda binaries to PATH - edit ~/.bashrc)
# This step is essential to let the system know the sources of the softwares installed with the cuda toolkit when they are called through the terminal
# To open the bashrc file, run this command

nano ~/.bashrc

# The nano editor will open in the terminal 
# Add the following lines to the end of the bashrc file
```


`export PATH=$PATH:/usr/local/cuda-12.6/bin`

`export LD_LIBRARY_PATH=/usr/local/cuda-12.6/targets/x86_64-linux/lib/:$LD_LIBRARY_PATH`




```bash
# save the file (ctrl+S) and exit (ctrl+X)
# Now run this command to execute the exports and add the new paths to the environment
source ~/.bashrc

#6. (Run the following to check if the PATH has been successfully updated):
nsys --version
ncu --version
nvcc --version

# All these must output versions of each software. In case an error arises, the installation was erroneous
```

### Give profilers GPU access

[Error Guide](https://developer.nvidia.com/nvidia-development-tools-solutions-err_nvgpuctrperm-permission-issue-performance-counters)

This is a common error that appears after successful installation of the toolkit. We need to perform the below steps to resolve it.

```shell
# In the folder /etc/modprobe.d - create a file nvprof.conf
sudo nano /etc/modprobe.d/nvprof.conf
# Add the following line to the file 
options nvidia NVreg_RestrictProfilingToAdminUsers=0

# save the file and close it
# ctrl+s to save  and then ctrl+x to exit

# run the following commands
```

```
sudo update-initramfs -u
sudo reboot # reboot system, this will fail your connection
# please press retry after a while
```



If this successfully runs, you are all set to use the cuda toolkit
## Step-3: Setting up a Python Environment, Installing PyCUDA and PyOpenCL

# NOTE: Once you setup the virtual environment and install dependencies in it, you can only work inside the virtual environment.
# Before you run scripts, be sure to activate the environment

For example if your virtual environment is called "cuda_cl", go to the directory where it is installed and run 

```shell
# FOR REFERENCE - DO NOT RUN
#############################
source cuda_cl/bin/activate#
#############################
# CONTINUE TO RUN FROM NOW
```

``` bash
#1.(Update system)
sudo apt update -y

#2. Install pre-requisites

sudo apt install python3-dev python3-pip python3-venv

#3. Create venv for development and activate

python3 -m venv cuda_cl
source cuda_cl/bin/activate

#(cuda_cl is a name given to the virtual environment. This can be replaced by any other name that you prefer)


# Now, your terminal will look like this:-
(cuda_cl)$
# This means the cuda_cl environment is active

# To deactivate the venv, you can run:
# DO NOTE EXECUTE THIS AT THIS STEP - PROVIDED JUST FOR REFERENCE
(cuda_cl)$deactivate

# The following installations will be done within the venv

#4. (Install prerequisites)
(cuda_cl)pip install numpy scipy pytest six matplotlib wheel mako Pillow pytest pybind11 six mock pytools

#5. (Install pycuda and pyopencl)

(cuda_cl)$pip install pycuda
(cuda_cl)$pip install pyopencl
(cuda_cl)$pip install siphash24


#6. (Verify Installation - OPTIONAL)

#Run the following code to query the device using pycuda and pyopencl

# create a file called install_check.py, add the following code, run it to test

# you can run 
```

```shell
(cuda_cl)$touch install_check.py
(cuda_cl)$nano install_check.py
```
Copy the below code into the editor

``` python

######################################
# install_check.py                    
                                      
import pycuda.driver as cuda          
import pycuda.autoinit                
import pyopencl as cl                  
                                      
# Check OpenCL devices                
platforms = cl.get_platforms()        
for platform in platforms:            
    devices = platform.get_devices()  
    for device in devices:            
        print(device.name)            
                                      
# Check CUDA device                   
print(cuda.Device(0).name())          
                                      
######################################
```
Once you are done adding these lines, press ctrl+s followed by ctrl+x (or ctrl+x and follow instructions to save file). Exit nano. Then run the python script using

```shell
(cuda_cl)/$python ./install_check.py
```



If you can import without any errors, the installation was successful.

Test ncu(the profiler) with the following - 
```shell
ncu --target-processes all -o test_ncu_report python3 install_check.py # this should ran without errors, warning is fine.
```

```bash
# 7. SETUP Jupyter Environment inside the created venv

(cuda_cl)$pip install jupyterlab
(cuda_cl)$pip install notebook

# config jupyter notebook -  will generate file at <base root>\.jupyter\jupyter_notebook_config.py

(cuda_cl)$jupyter notebook --generate-config

# This will generate a config file and print it location. Open the file using nano

(cuda_cl)$nano ~/.jupyter/jupyter_notebook_config.py #Edit the file

# Add these lines into the file below the first statement seen (c.NotebookApp)
```
```shell
#####################################################################
c.NotebookApp.ip = "*"                                               
c.NotebookApp.open_browser = False                                   
c.NotebookApp.port = 9999 
#####################################################################
```
Once you are done adding these lines, press ctrl+s followed by ctrl+x (or ctrl+x and follow instructions to save file)

```shell
# The run this command to setup a password
(cuda_cl)$jupyter notebook password #<add custom password or press enter>

# will prompt you to enter password - choose to enter as per wish - can also hit enter for empty password

# Addition jupyter lab extension for profiling with nvidia tools
(cuda_cl)$pip install jupyterlab-nvidia-nsight

# Boot up your jupyter notebook
(cuda_cl)$ jupyter notebook
# Go back to your GCP VM instance page, look for the External IP and append it with the port you used(e.g 9999), open your browser and enter
http://34.16.248.133:9999/
```
## Go back to your GCP VM instance page, Boot up another SSH Shell
```
sudo apt install gh -y # install the github CLI
gh auth login # authorize the gh on your machine
# then click enter all the way through(login with browser), follow the instruction and go to https://github.com/login/device, enter the code and click enter.

Learn about git by yourself, here is a brief tutorial on the workflow
# Then clone your repo(after you accept the Github classroom assignment)
# Work in the repo with jupyter notebook
# add all files in the repo 
# commit changes in the repo
# push the repo to the remote
```

## Note: Turn off(stop) your VM when you are not using the instance. 

Since GCP is billed hourly, in order to save credits for use throughout the semester, please turn off your VM when you don't use it. 

You can spin the VM back on when you use it next time, just note that the IP address might change.

## Step-4: Misc options

The setup above works very well....most of the time. Unfortunately people have been facing issues with the NVIDIA driver crashing out of the blue! When one attempts a simple reinstall, they often encounter a driver issue. While resolutions exist for these problems, resolving them eats up a lot of precious time that one would rather spend on solving parallel computing problems and getting better at pycuda/pyopencl. 

It is recommended that everyone sets up an ubuntu VM from scratch as the guide instructs, but if driver issues are encountered, one can switch to a public image.

While the installation performed earlier is for CUDA toolkit 12.6, public images for "Deep Learning on Linux" seem to come with 12.3 at best. This is accepted. One can "Deep Learning VM with CUDA 12.3 M125" image. 

![dlonlinux](images/new/dlonlinux.png)

This comes with cuda toolkit installed by default. The required setup for this would be completing the final part of Step-2 - "Give profilers GPU access". This needs to be followed up by Step-3