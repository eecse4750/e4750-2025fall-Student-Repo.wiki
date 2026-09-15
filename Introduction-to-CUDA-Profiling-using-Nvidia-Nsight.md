# Introduction to CUDA Profiling using Nvidia Nsight

## What is profiling?

When you are in the business of making efficient, fast code, you need tools that help you iron out inefficiencies and bottlenecks that might be slowing down your programs. 

Code profiling will give you answers to questions like:

* How long does the execution of a portion of my code take?
* How much memory is this process occupying at runtime?
* Is there some unseen overhead causing the code to be slower than expected?
* Core usage, either on CPU or GPU

Tools that allow you to collate and interpret such details are called code profilers.

CUDA Profiling allows you to find answers to such questions and is therefore an indispensable tool. Until 2020 this tool used to be called Nvidia Visual Profiler (NVVP and NVProf). From 2020 Nvidia has moved to a new profiler Nvidia Nsight which has three components NSight Systems, Nsight Compute, Nsight Graphics.

## Prerequisite for running on GCP VM
Either you can run nsight as administrator/root or execute the following commands to allow non administrators to run profiling.
* Create and open .conf file (e.g. profile.conf) in folder /etc/modprobe.d
```shell
sudo nano /etc/modprobe.d/profile.conf
```
* Add below line in profile.conf
```shell
options nvidia "NVreg_RestrictProfilingToAdminUsers=0"
```
* Close file /etc/modprobe.d/profile.conf
* run the following command:
```shell
sudo update-initramfs -u
```
* Reboot the system using:
```
sudo reboot
```


## Part 1: Nsight Compute

Relevant Links:
1. https://developer.nvidia.com/nsight-compute
2. https://developer.nvidia.com/tools-overview/nsight-compute/get-started
3. https://docs.nvidia.com/nsight-compute/NsightComputeCli/index.html

### Profiling with `Nsight Compute`

Run a command in the same vein as example below.
```shell
(cuda_cl)$ ncu -o metrics python test.py > output.txt
```
For all metrics:
```shell
(cuda_cl)$ ncu --target-processes all --set full -o <output_name> python <your_script>.py
```
This command will profile the code in test.py and pipe the output to output.txt. Also a report will be generated with file name: "metrics.nsight-cuprof-report"

Make sure to add the following line at the top of your python file.
 
```python
#!/usr/bin/env python

"""
.
.
.
Python Code
.
.
.
"""
```

Also, make sure your code is executable by running:
```shell
$ chmod u+x my_pycuda_code.py
```

### Viewing the profiling result with Nsight Compute GUI

Note: For this you may first setup a GUI using VNC Viewer, please refer to https://github.com/eecse4750/e4750_2021Fall_students_repo/wiki/VM-GUI-Setup for instructions.
<!-- 
Make sure you run the following command on GUI to view the profiling output:

```shell
nv-nsight-cu metrics.nsight-cuprof-report
``` -->

<!-- Please ignore the output on the CLI. (should be a bunch of warnings/errors). -->

You can also install the Nsight Compute software on your local PC/Mac through [this](https://developer.nvidia.com/tools-overview/nsight-compute/get-started) link. After you run the CLI command on the cloud and generate the output report, you can download the report onto your local system and visualize it using the already installed Nsight software.

## Part 2: Nsight Systems

Relevant Links:
1. https://developer.nvidia.com/nsight-systems
2. https://developer.nvidia.com/nsight-systems/get-started
3. https://docs.nvidia.com/nsight-systems/UserGuide/index.html

### Profiling with `Nsight Systems`

While Nsight Compute looks *inside* a single kernel (memory throughput, occupancy, warp stalls, etc.), Nsight Systems looks at the *whole program* as a timeline: when each kernel was launched, how long host-to-device / device-to-host memory copies took, and where the CPU (your Python code) was sitting idle waiting for the GPU. Use Nsight Systems first to find out *which* part of your program is slow, and then Nsight Compute to find out *why* that kernel is slow.

Nsight Systems (`nsys`) is installed together with the CUDA toolkit, so no additional installation is needed on the VM. Run a command in the same vein as example below.
```shell
(cuda_cl)$ nsys profile -o timeline python test.py
```
To also record the CPU side (system calls, host functions) together with the GPU activity:
```shell
(cuda_cl)$ nsys profile --trace=cuda,nvtx,osrt -o <output_name> python <your_script>.py
```
This command will profile the code in test.py and generate a report with file name: "timeline.nsys-rep". If a report with the same name already exists, add `--force-overwrite true` to the command.

Note that unlike `ncu`, `nsys` does not need the `--target-processes all` flag, and basic tracing does not require the "Prerequisite for running on GCP VM" steps above (they are only needed if you enable GPU metrics sampling with `--gpu-metrics-device`).

### Viewing the profiling result with Nsight Systems GUI

Note: For this you may first setup a GUI using VNC Viewer, please refer to https://github.com/eecse4750/e4750_2021Fall_students_repo/wiki/VM-GUI-Setup for instructions.

You can also install the Nsight Systems software on your local PC/Mac through [this](https://developer.nvidia.com/nsight-systems/get-started) link. After you run the CLI command on the cloud and generate the `.nsys-rep` report, you can download the report onto your local system and open it (File -> Open) using the already installed Nsight Systems software. The timeline view shows CUDA API calls, kernel executions and memory transfers on separate rows so you can see how they overlap in time.
