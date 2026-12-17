---
technologies: "Apptainer"
category: "Explanation and use of technology"
difficulty: "Intermediate"
---

# Apptainer

## Used material

1. <span id="used-material-1"></span> [Apptainer containers](https://docs.csc.fi/supercomputing/containers)

2. <span id="used-material-2"></span> [Satama r_installation_aida](https://satama.csc.fi/harbor/projects/144/repositories)

3. <span id="used-material-3"></span> [Extend CSC based ML containers using sandox on Roihu](https://docs.csc.fi/support/tutorials/ml-guide/container-extend/)

4. <span id="used-material-4"></span> [Roihu container examples](https://docs.csc.fi/supercomputing/containers/examples/#example-roihu-cpu-base-container-with-osu-micro-benchmarks)

5. <span id="used-material-5"></span> [LUMI Singularity](https://docs.lumi-supercomputer.eu/software/containers/singularity/)

6. <span id="used-material-6"></span> [LUMI AI Software Environment](https://docs.lumi-supercomputer.eu/laif/software/ai-environment/)

7. <span id="used-material-7"></span> [LUMI Interactive Slurm jobs](https://docs.lumi-supercomputer.eu/runjobs/scheduled-jobs/interactive/#interactive-slurm-jobs)

8. <span id="used-material-8"></span> [DockerHub lumiaifactory/lumi-multitorch](https://hub.docker.com/r/lumiaifactory/lumi-multitorch)

9. <span id="used-material-9"></span> [LUMI apptainer containers](https://docs.csc.fi/supercomputing/containers/lumi/)

10. <span id="used-material-10"></span> [LUMI AI guide](https://github.com/Lumi-supercomputer/LUMI-AI-Guide)

## What is Apptainer?

Apptainer (previously called Singularity) is used in HPC platforms for the following reasons:

- Built around multi-user security to enable straightforward bundling of software and reduce strain on file systems (mature)

- Enables decoupling custom software stacks from platform details, creating a self-contained file tree and simplifying batch job configuration (abstraction)

- Can be converted into/from a Docker image that enables reproducible environments that can easily utilize the provided infrastructure file systems and hardware (interoperable)

These features make the default container tool in HPC, enabling us to simplify setup and configuration for running integrated Ray clusters in Roihu and LUMI. 

## How to use Apptainer?

Assuming you have done the preparations and understood the concepts described in the [supercomputers chapters](./01_supercomputers.md), we can use information provided by |[(1)](#used-material-1), [(2)](#used-material-2), [(3)](#used-material-3), [(4)](#used-material-4)| to build container images in roihu GPU using the [.def files](./apptainer/) with the following steps:

1. Connect to the roihu GPU and check workspaces

```
ssh roihu-gpu
csc-workspaces
```

2. Move to the scratch folder of the target project and configure apptainer cache

```
cd /scratch/project_(csc_project_numbers)
export APPTAINER_CACHEDIR=/scratch/project_(csc_project_numbers)/$USER/.apptainer
```

3. Copy the .def files into the scratch

```
nano roihu-gpu-ray-cluster.def
CTRL + X 
Y
cat roihu-gpu-ray-cluster.def
```

4. Build the image on compute node

```
sinteractive --account project_(csc_project_numbers) --cores 4 --time 0:50:00
export APPTAINER_CACHEDIR=/scratch/project_(csc_project_numbers)/$USER/.apptainer
apptainer build --fakeroot --bind="$TMPDIR:/tmp" roihu-gpu-ray-cluster.sif roihu-gpu-ray-cluster.def
```

5. You can check the pip list

```
apptainer exec roihu-gpu-ray-cluster.sif pip --no-cache list
```

6. Stop the session

```
exit
```

We can now utilize these images to create a Ray cluster batch job. This process would be very similar if we did it on Roihu CPU, with the difference being the .def file used. Because CSC doesn't provide ready-made ML images for Roihu-CPU, we will not use it in our use case. For full CPU runs, we will instead utilize LUMI, where we can use information provided by |[(5)](#used-material-5), [(6)](#used-material-6), [(7)](#used-material-7), [(8)](#used-material-8), [(9)](#used-material-9), [(10)](#used-material-10)| to build a container image with the following steps:

1. Connect to the LUMI and check workspaces

```
ssh lumi
lumi-workspaces
```

2. Move to the scratch folder of the target project and configure singularity cache

```
cd /scratch/project_(csc_project_numbers)
module load CrayEnv
module load PRoot
mkdir -p /tmp/$USER
export SINGULARITY_TMPDIR=/tmp/$USER
export SINGULARITY_CACHEDIR=/tmp/$USER
```

3. Copy the .def files into the scratch

```
nano lumi-ray-cluster.def
CTRL + X 
Y
cat lumi-ray-cluster.def
```

4. Build the image on compute node

```
srun --account=(csc_project_numbers) --partition=small --time=00:50:00 --nodes=1 --cpus-per-task=1 --mem=60G --pty bash
export SINGULARITY_TMPDIR=/tmp/$USER
export SINGULARITY_CACHEDIR=/tmp/$USER
mkdir -p /tmp/$USER
module load CrayEnv
module load PRoot
singularity build lumi-ray-cluster.sif lumi-ray-cluster.def
```

5. You can check the pip list

```
singularity exec lumi-ray-cluster.sif pip list
```

6. Stop the session

```
exit
```

With this, we have created apptainer container images to enable running Ray clusters in Roihu GPU and LUMI for our workflows. We will show later how to run and integrate the Ray clusters to enable local-cloud-HPC workflows.

---