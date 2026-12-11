---
technologies: "High-performance computing"
category: "Explanations and use of technology"
difficulty: "Intermediate"
---

# High-performance computing

## Used material

1. <span id="used-material-1"></span> [A Design Framework for Cloud-HPC Integration in MLOps](https://dl.acm.org/doi/10.1145/3672608.3707866)

2. <span id="used-material-2"></span> [Accounts](https://docs.csc.fi/accounts/)

3. <span id="used-material-3"></span> [Creating a new project](https://docs.csc.fi/accounts/how-to-create-new-project/)

4. <span id="used-material-4"></span> [Adding service access for a project](https://docs.csc.fi/accounts/how-to-add-service-access-for-project/)

5. <span id="used-material-5"></span> [Billing](https://docs.csc.fi/supercomputing/hpc-billing/)

6. <span id="used-material-6"></span> [Roihu supercomputer](https://docs.csc.fi/supercomputing/systems-roihu/)

7. <span id="used-material-7"></span> [LUMI Overview](https://docs.lumi-supercomputer.eu/hardware/)

8. <span id="used-material-8"></span> [Roihu Usage Policy](https://docs.csc.fi/supercomputing/usage-policy/)

9. <span id="used-material-9"></span> [Roihu AI tools](https://docs.csc.fi/supercomputing/ai-tools/)

10. <span id="used-material-10"></span> [LUMI Terms and policies](https://lumi-supercomputer.eu/termsandpolicies/)

11. <span id="used-material-11"></span> [LUMI AI Agent guide](https://docs.lumi-supercomputer.eu/development/ai-tools/ai-agent-guide/#common-problems-with-ai-agents-and-how-to-avoid-them)

12. <span id="used-material-12"></span> [Getting started with Roihu](https://docs.csc.fi/support/tutorials/roihu)

13. <span id="used-material-13"></span> [Connecting to CSC supercomputers](https://docs.csc.fi/supercomputing/connecting/)

14. <span id="used-material-14"></span> [SSH client on macOS and Linux](https://docs.csc.fi/supercomputing/connecting/ssh-unix/)

15. <span id="used-material-15"></span> [LUMI Get Started](https://docs.lumi-supercomputer.eu/firststeps/)

16. <span id="used-material-16"></span> [Roihu Lustre file system](https://docs.csc.fi/supercomputing/lustre/)

17. <span id="used-material-17"></span> [Roihu disk areas](https://docs.csc.fi/supercomputing/disk/)

18. <span id="used-material-18"></span> [LUMI Luster](https://docs.lumi-supercomputer.eu/storage/parallel-filesystems/lustre/)

19. <span id="used-material-19"></span> [LUMI Storage Overview](https://docs.lumi-supercomputer.eu/storage/)

20. <span id="used-material-20"></span> [Roihu running jobs](https://docs.csc.fi/supercomputing/running/)

21. <span id="used-material-21"></span> [LUMI Slurm quickstart](https://docs.lumi-supercomputer.eu/runjobs/scheduled-jobs/slurm-quickstart/)

22. <span id="used-material-22"></span> [Example batch job scripts for Roihu](https://docs.csc.fi/supercomputing/running/example-job-scripts-roihu/)

23. <span id="used-material-23"></span> [LUMI-G example batch scripts](https://docs.lumi-supercomputer.eu/runjobs/scheduled-jobs/lumig-job/)

24. <span id="used-material-24"></span> [LUMI-C example batch scripts](https://docs.lumi-supercomputer.eu/runjobs/scheduled-jobs/lumic-job/)

25. <span id="used-material-25"></span> [SLURM Quick Start User Guide](https://slurm.schedmd.com/quickstart.html)

26. <span id="used-material-26"></span> [CSC summerschool](https://github.com/csc-training/summerschool)

27. <span id="used-material-27"></span> [CSC Using sacct and seff to understand resource usage of finished jobs](https://csc-training.github.io/csc-env-eff/hands-on/batch_resources/tutorial_sacct_and_seff.html)

28. <span id="used-material-28"></span> [SLURM Sacct](https://slurm.schedmd.com/sacct.html)

29. <span id="used-material-29"></span> [CSC GPU-accelerated machine learning](https://docs.csc.fi/support/tutorials/ml-guide/gpu/)

30. <span id="used-material-30"></span> [LUMI Performance analysis strategies](https://docs.lumi-supercomputer.eu/development/profiling/strategies/)

31. <span id="used-material-31"></span> [LUMI Energy consumption](https://docs.lumi-supercomputer.eu/runjobs/scheduled-jobs/jobenergy/)

32. <span id="used-material-32"></span> [LUMI Billing policy](https://docs.lumi-supercomputer.eu/runjobs/lumi_env/billing/)

## Why use high-performance computing?

High-performance computing (HPC) is the easiest way to access the necessary scale and hardware required by heavy MLOps and LLMOps workflows [(1)](#used-material-1). HPC platforms are used for the following reasons:

- Proven distributed hardware operations with battle-tested workload scheduling, with the option to use preconfigured tools (mature)

- Consistent interfaces that separate compute from workflows and hide the cluster complexity (abstraction)

- Provide widely used open-source tools that reduce vendor lock-in and can be made to interact with other infrastructures (interoperability)

These enable us to integrate and use HPC platforms to run various batch jobs, which we will use to scale and speed up the workflows we have created across local and cloud infrastructure. 

## How to use high-performance computing?

In a similar manner to the [cPouta chapter](../part-4/02_cpouta.md), you need to have a MyCSC account [(2)](#used-material-2), have a CSC project and a LUMI project [(3)](#used-material-3), add the Roihu service [(4)](#used-material-4), and have CPU/GPU billing units [(5)](#used-material-5). Be aware that LUMI projects are harder to get. Assuming you have both Roihu [(6)](#used-material-6) and LUMI [(7)](#used-material-7) access, let's begin by considering the security HPC constraint set by [environment constraints chapter](../part-7/02_enviroment_constraints.md) with the context provided by |[(8)](#used-material-8), [(9)](#used-material-9), [(10)](#used-material-10), [(11)](#used-material-11)|:

- Secured individual access (SIA): Enforces the utilization of the HPC platform by individual users and their tools via a secure communication protocol
    - Do not give your CSC password, SSH keys, or FirecREST tokens to an agent hosted on a system that you do not control, such as a web-based chatbot with tool calling or a cloud-based AI-assisted IDE.
    - Do not start an MCP server, a reverse tunnel, or a similar service on Roihu that lets an agent running on a system you do not control execute commands on Roihu
    - Do not give your password, SSH key, or any other credential to an agent running on a third-party system
    - The LUMI Terms of Use prohibit credential sharing, which means that you should never share your LUMI credentials or let another party access LUMI using them. In the context of AI agents, you are in breach of this rule when you provide LUMI access to an agent running on a system that you do not control.

This constraint is explained and justified with the following LUMI's did you know texts:

```
Sharing accounts is strictly forbidden on LUMI. When discovered, you will be 
banned from the system. This is not only about sharing with physical people,
but it is also forbidden to give third-party services access to your account or
software running under your account, which is, e.g., the case when you use
VSCode remote tunnels rather than the VSCode Remote ssh plugin, or when you
use Ngrok. This list is not exhaustive. There are many other such services,
e.g., some use cases of cloudflare or Gradio.

Also forbidden is to run a server on LUMI and make that server accessible 
to others than yourself, e.g., through an ssh tunnel from a publicly accessible
machine, as that effectively allows others to trigger the execution of code
on LUMI and hence is also a way of sharing accounts.

Internet-accessible services are typically run in a fully isolated environment
and often in a so-called "demilitarized zone" from which it is extremely hard
to get access to other computers at that site. This is exactly the opposite of
what a supercomputer is, as that is a "shared nearly everything" setup to enable
users to run large parallel jobs easily and efficiently, so opening up your
account to the outside world poses a high security risk, not only to you, but
also to other users of LUMI. LUMI is not a cloud infrastructure where virtual
machines and/or containers offer protection to other users and the system
itself.
```

We can conclude that we can achieve SIA by protecting our credentials and preventing anyone other than us from using the compute provided by Roihu and LUMI. Due to the aim of connecting Ray clusters running in Roihu and LUMI into a cPouta VM that only we can use to enable running the Ray scripts created for local-cloud workflows, we need to at least restrict connections to the VM with firewalls, utilize the VM connections via secure connections, and use containers to isolate areas. We will cover these later, so let's start by connecting to Roihu and LUMI via SSH using these steps:

1. Follow |[(12)](#used-material-12), [(13)](#used-material-13), [(14)](#used-material-14), [(15)](#used-material-15)| to setup SSH keys.

2. Create SSH configs for Roihu and LUMI.

```
Host roihu-cpu
HostName roihu-cpu.csc.fi
User (csc-user)
IdentityFile (path to .pem file)
CertificateFile (path to .pub file)

Host roihu-gpu
HostName roihu-gpu.csc.fi
User (csc-user)
IdentityFile (path to .pem file)
CertificateFile (path to .pub file)

Host lumi
Hostname lumi.csc.fi
User (csc-user)
IdentityFile (path to .pem file)
```

3. Connect to the platforms. Remember to renew the SSH certificate for Roihu.

```
ssh roihu-cpu
ssh roihu-gpu
ssh lumi
```

4. Confirm that you can see your project.

```
csc-workspaces
lumi-workspaces
```

With this, please read |[(16)](#used-material-16), [(17)](#used-material-17), [(18)](#used-material-18), [(19)](#used-material-19)| to understanad the Luster file system. A summary of these is the following file management best practices:

- Try to avoid creating or using large amounts of small files
- Personal directories are used for configuration files and minor personal data
- Scratch directories are used for temporary input and output files of programs
- Project directories are used for storing shared code and programs

A good rule of thumb, when working with HPC platforms is to consider and recheck your actions against available documentation to confirm that there will not be any effects on the cluster performance. Bad practices can and will effect other cluster users, which is why it is recommended to be more careful with HPC platforms than local and cloud platfroms, where your mistakes only effect you. 

This need to double check is especially important, when we start to create the automation for HPC interactions, because bad code that runs multiple times a second can slow down services and at worst crash the whole system. 

## How to use SLURM?

Please read |[(20)](#used-material-20), [(21)](#used-material-21)|. A summary of these is that SLURM interactions can be divided into:

1. Resources: Define the requested resources and time
2. Code: Instructions executed with the given resources
3. Commands: Instructions for the SLURM system

Different SLURM HPC platforms usually have similar resource formats with small differences. For our use case, the example resource template is:

```
#!/bin/bash
#SBATCH --job-name=ray-cluster
#SBATCH --account=project_(your_project_code)
#SBATCH --partition=(suitable_parition)
#SBATCH --time=00:10:00
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1 --cpus-per-task=72
#SBATCH --gres=gpu:gh200:1
#SBATCH --mem=217086
```

In this template, we see the following commands:

- job-name: Given name for the job
- account: Your MyCSC project with platform access
- partition: Node group with a set amount of resources (HPC platforms have unique partitions)
- time: Given time for running the job
- nodes: Number of compute nodes
- ntasks-per-node: Number of tasks invoked on a node
- cpus-per-task: Amount of CPUs per task
- gres: Amount of GPUs per node
- mem: Amount of available RAM per node

Batch jobs are written as .sh files with execution instructions on configuration, used software, and running code. For examples, see |[(22)](#used-material-22), [(23)](#used-material-23), [(24)](#used-material-24)|. Be aware that some jobs require SLURM commands [(25)](#used-material-25) with the most important ones for our use case being:

- scontrol: Enables checking and modifying SLURM configuration and state
- srun: Enables running a job in parallel

When we have created the wanted batch jobs, we can interact with SLURM using the following commands:

- Submitting a batch job.

```
sbatch (batch_job_file)
```

- Checking current jobs.

```
squeue --me
```

- Canceling a specific job.

```
scancel (jobid)
```

- Getting information about jobs.

```
sacct
```

With this, we can interact with SLURM for our use case. You can find further material in [(26)](#used-material-26).

## How to use Sacct?

Please read |[(27)](#used-material-27), [(28)](#used-material-28)| to understand how SLURM Sacct can be used to monitor jobs. In our case we will collect data from jobs in the following way:

```
sacct -o (wanted_fields) -j (job_id)
```

The fields we are intrested in are:

- JobID: Batch job number identifier
- JobName: Batch job name identifier
- Account: Used MyCSC account
- Partition: Used platform partition
- ReqCPUs: Number of requested CPUs
- AllocCPUs: Allocated CPUs
- ReqNodes: Number of requested nodes
- AllocNodes: Allocated nodes
- State: State of the batch job
- AveCPU: Average CPU time of all tasks
- AveCPUFreq: Average CPU frequency in kHz across all tasks
- AveDiskRead: Average number of bytes read by all tasks
- AveDiskWrite: Average number of bytes written by all tasks
- Timelimit: Given time limit of a batch job
- Submit: Time the job was submitted
- Start: Time the job was started
- Elapsed: The batch job's elapsed time
- Planned: Amount of wall clock time that was used as planned
- End: Time the job was terminated
- PlannedCPU: CPU seconds that were used as planned
- CPUTime: Used time
- TotalCPU: SystemCPU and UserCPU time used by the job

We will use these fields later to obtain performance approximations for the Ray clusters, which we can then store, analyze, and monitor using various OSS applications.

## How to monitor jobs?

For our use case, the most important categories to monitor are:

1. Logs
2. Consumption
3. Efficiency

For logs, we can store the files created by the batch job for further debugging by downloading them and storing them in Allas. Unfortunately, consumption and efficiency are trickier. Please check |[(29)](#used-material-29), [(30)](#used-material-30), [(31)](#used-material-31)| to understand how consumption and effiency monitoring is done. In the case of Roihu, we can get both using: 

```
seff (job_id)
```

LUMI has no such command, so we need to use Sacct alongside the formulas in [(32)](#used-material-32) to calculate consumption. Fortunately, we can use CUDA and ROCm commands to measure GPU utilization and provide more accurate job efficiency:

```
# Roihu
# Get job
squeue --me
# Give NODELIST name
ssh <nodename> nvidia-smi
# Continus watch
ssh <nodename> -t watch nvidia-smi

# LUMI
# Get job
squeue --me
# Use job id
srun --interactive --pty --jobid=<jobid> rocm-smi
# Continuous watch
srun --interactive --pty --jobid=<jobid> watch rocm-smi
```

---