# The `parasol-nvidia-dl` Image

`parasol-nvidia-dl` is a GPU image for deep learning, built on NVIDIA's CUDA
Deep Learning container supplemented with PyTorch, JupyterLab and many other packages.
The container emphasizes full functionality for a broad set of CUDA libraries, compilers and tools.

IT Services (ITS) maintains it for PARASOL (formerly DSMLP) and Datahub in addition to the
standard images. Find out what it contains, how it differs from
`scipy-ml-notebook`, and how to launch and pin it.

| At a glance | |
|---|---|
| Image | `ghcr.io/ucsd-ets/parasol-nvidia-dl:stable` |
| Launch command | `launch-parasol-dl.sh`, on the login node |
| Includes | CUDA 13, PyTorch, and JupyterLab, on Python 3.13 |
| Personal packages | Installed with `mkvenv` |

## What the Image Contains

The image starts from NVIDIA's [CUDA Deep Learning](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/cuda-dl-base) base image with the full set of CUDA libraries, compilers and tools.  Atop that are added PyTorch and many other packages, with a goal of rough parity to `scipy-ml-notebook`.

| Part | Contents |
|---|---|
| CUDA layer, from NVIDIA | The CUDA 13 toolkit with the `nvcc` compiler, cuDNN, NCCL, TensorRT, Nsight Systems, Nsight Compute, and Open MPI |
| Operating system | Ubuntu 24.04 with the packages the standard images add, such as `git`, `tmux`, `screen`, `htop`, and `vim`, plus debuggers, numerical libraries, command-line tools for research code, and man pages |
| Python | Python 3.13 with JupyterLab, Jupyter Notebook, and `uv` |
| PyTorch | PyTorch, torchvision, and torchaudio, which use the CUDA layer's cuDNN and NCCL |
| Python libraries | Libraries for data analysis, plotting, natural language processing, and deep learning, among them pandas, SciPy, scikit-learn, Matplotlib, Hugging Face Transformers, spaCy, and OpenCV |
| Command-line tools | `mkvenv`, `micromamba`, `gh`, `rclone`, and `kubectl` |

In a terminal, `python3`, `pip`, and `jupyter` are the image's own, and the
default kernel, **Python 3 (ipykernel)**, runs the same Python. That Python is
read-only, so packages for your own use go into a virtual environment. See
[Customizing `parasol-nvidia-dl`](customizing-parasol-nvidia-dl.md).

### Differences from `scipy-ml-notebook`

`parasol-nvidia-dl` does not replace `scipy-ml-notebook`, the standard GPU
image. The two differ in what they are built on and in what they include.

| | `scipy-ml-notebook` | `parasol-nvidia-dl` |
|---|---|---|
| Base image | The Jupyter project's image, through `datascience-notebook` | NVIDIA's CUDA Deep Learning image |
| CUDA | See [CUDA Versions](../gpu-access/gpu-hardware.md#cuda-versions) | CUDA 13 |
| Deep learning frameworks | PyTorch and TensorFlow | PyTorch |
| Languages | Python, R, and Julia | Python |
| nbgrader | Included | Not included |
| Nsight Systems and Nsight Compute | Not included | Included |
| The image's Python | A conda environment | Managed with `uv`. |
| Python packages for your own use | A virtual environment made with `python3 -m venv`. See [Customizing an Environment](customizing-your-environment.md) | A virtual environment made with `mkvenv`. See [Customizing parasol-nvidia-dl](customizing-parasol-nvidia-dl.md). |

Work that needs R, Julia, TensorFlow, or nbgrader runs on a standard image. See
[Standard Images](standard-images.md#standard-images).

### JupyterLab Extensions

JupyterLab's extensions come from the image. It includes the extensions that
display widgets, interactive Matplotlib figures (`%matplotlib widget`), and
Plotly figures, and the GPU tools in
[GPU Monitoring and Profiling](#gpu-monitoring-and-profiling). The extension
manager is read-only, and an extension installed into a virtual environment
does not load.

### Models and Caches

spaCy comes with its small English pipeline, `en_core_web_sm`. Other spaCy
models are packages, so they install into a virtual environment.

Hugging Face and sentence-transformers models download into
`~/.cache/huggingface` the first time code loads them, and larger models take
several GB. The cache is in your home directory and counts against its quota.
See
[Workspace and Personal Quotas](../workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas).

## Image Layers

```text
nvcr.io/nvidia/cuda-dl-base       NVIDIA's CUDA Deep Learning image, on Ubuntu 24.04
  └── parasol-nvidia-dl           + operating system packages, Python 3.13, JupyterLab,
                                    PyTorch, and Python libraries
```

`parasol-nvidia-dl` does not derive from `datascience-notebook` or from the
Jupyter project's images, so it does not inherit their contents. See
[Image Inheritance](standard-images.md#image-inheritance) for how the standard
images build on one another.

## Image Name and Tags

The image is published to the GitHub Container Registry as
`ghcr.io/ucsd-ets/parasol-nvidia-dl:<tag>`:

```text
ghcr.io/ucsd-ets/parasol-nvidia-dl:stable
ghcr.io/ucsd-ets/parasol-nvidia-dl:2027.1
```

| Tag form | Behavior |
|---|---|
| `:stable` | Follows each update. Always the current build. |
| A dated tag, such as `:2027.1` | Fixed. That build, until you name a different one. |

A dated tag names the year and the quarter of the build: `2027.1` is the Winter
2027 image. A session that must not change partway through a term uses a dated
tag. See [Pinning](#pinning).

## Launching a Session

### Command-Line Sessions

On the login node, `launch-parasol-dl.sh` starts a session on the image:

*Run on the login node*
```bash
launch-parasol-dl.sh -W <workspace-id> -g 1 -l gpu-class=medium
```

`launch-parasol-dl.sh` is a wrapper script. It selects the image's `:stable`
tag, starts with the same default CPU and memory as the other wrapper scripts
and with no GPU, and hands every option to `launch.sh`. See
[Default Resources](../running-jobs/launch-sh-reference.md#default-resources)
for those defaults.

`launch-parasol-dl.sh` does not launch without a workspace. If your workspace is
set when you sign in to the login node, `-W` is optional. Otherwise, name the
workspace with `-W`, and take its ID from `workspace --list`. See
[Listing Workspace IDs](../workspaces-and-storage/what-a-workspace-is.md#listing-workspace-ids).

`-g 1 -l gpu-class=medium` requests one GPU of the `medium` class, and a GPU
request needs both the count and the class label. Launching a GPU session
spends the workspace's Service Unit budget. See
[Requesting a Class](../gpu-access/gpu-classes.md#requesting-a-class) for the
classes and
[On-Demand Lease Charges](../gpu-access/service-units-and-budgets.md#on-demand-lease-charges)
for the charge.

### Datahub Sessions

On Datahub, a workspace's environment menu offers the image only where ITS has
added it to that workspace. To have it added to a course or lab workspace, write
to [parasol@ucsd.edu](mailto:parasol@ucsd.edu) and name the workspace. See
[Environment Menu](../access/datahub-in-the-browser.md#environment-menu) for
who sets a course's menu.

### Startup Time

The image is about 8 GB to download. On a node that does not yet hold it, a
session starts only after the image has been copied to the node, which can take
a few minutes or longer. See
[Slow Image Download](../access/sign-in-and-session-problems.md#slow-image-download)
for start times, and
[Pulling a Large Image Ahead of a Session](building-a-custom-image.md#pulling-a-large-image-ahead-of-a-session)
for downloading the image before a session needs it.

## GPU Monitoring and Profiling

| Tool | Where it runs | What it shows |
|---|---|---|
| GPU dashboards | The **GPU Dashboards** tab in JupyterLab's left sidebar | Live charts, among them **GPU Utilization**, **GPU Memory**, and **Machine Resources** |
| `nvitop` | A terminal | An interactive view of the GPU, like `nvidia-smi` |
| Nsight Systems and Nsight Compute | The **NVIDIA Nsight** menu in a notebook, or `nsys` and `ncu` in a terminal | A profile of notebook cells or of a whole program |

Both Nsight profilers work on PARASOL, because GPU performance counters are
open to you inside the container. See
[CUDA Profiling](../gpu-access/gpu-hardware.md#cuda-profiling) for what each
profiler shows and for `nsys` and `ncu` on the command line.

### Profiling Notebook Cells

1. **Start the profiler**
   In a notebook, select **NVIDIA Nsight → Profiling with Nsight Systems...**
   or **Profiling with Nsight Compute...**. The kernel restarts under the
   profiler.
2. **Run the cells under it**
   Select the cells to profile, then select
   **NVIDIA Nsight → Run and profile selected cells...**.
3. **Open the report**
   The profiler saves a `.nsys-rep` or `.ncu-rep` file next to the notebook.
   Download it and open it in NVIDIA's desktop application of the same name.

The menu's **Display Nsight UI via Nsight Streamer** item needs a Docker
daemon, which a container on PARASOL does not have.

### GPU Use on a MIG Slice

On a Multi-Instance GPU (MIG) slice, NVIDIA's driver does not report how busy
the GPU is, so the **GPU Utilization** chart stays empty or reads N/A. Memory
figures are still reported. See
[MIG Slices](../gpu-access/gpu-hardware.md#mig-slices).

## CPU Thread Limits

A container sees every core of its node, not only the cores it may use, so
libraries such as OpenBLAS and PyTorch would start one thread for each core of
the node. The image sets `OMP_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, and
`MKL_NUM_THREADS` to the container's CPU limit, the value `-c` sets, in Jupyter
kernels, terminals, and shell scripts. A value you set yourself takes
precedence. See
[Resource Requests and Limits](../running-jobs/launch-sh-reference.md#resource-requests-and-limits)
for the limit.

## Finding the Package List

Package versions change with each build. A session reports what its own build
contains:

*Run in a terminal inside the container*
```bash
cat /usr/local/share/parasol/image   # the build this session runs
pip list                             # Python packages and their versions
nvcc --version                       # the CUDA toolkit version
```

The Dockerfile and the package lists the image is built from are in the
[`ucsd-ets/parasol-nvidia-dl`](https://github.com/ucsd-ets/parasol-nvidia-dl)
repository. Its README lists the current versions of CUDA, cuDNN, NCCL,
TensorRT, and PyTorch.

## Image Updates

ITS builds the image and updates it on the same schedule as the standard
images. See [Image Updates](standard-images.md#image-updates) for the schedule.
Send feedback on the image to [parasol@ucsd.edu](mailto:parasol@ucsd.edu).

An update can change the versions of the packages a virtual environment reuses
from the image. An environment made with `mkvenv` checks for that each time it
starts. See
[After an Image Update](customizing-parasol-nvidia-dl.md#after-an-image-update).

## Pinning

### Pinning from the Command Line

`-i` replaces the image the wrapper selects, so a dated tag pins that launch:

*Run on the login node*
```bash
launch-parasol-dl.sh -W <workspace-id> -i ghcr.io/ucsd-ets/parasol-nvidia-dl:2027.1
```

This affects only your own launches. It does not change the image a workspace
offers on Datahub.

### Pinning a Workspace

ITS pins the image a workspace offers on Datahub to a dated tag on request, by
ticket to [parasol@ucsd.edu](mailto:parasol@ucsd.edu), as it does for the
standard images. A pinned image stops receiving updates, including security
fixes. See [Pinning a Workspace](standard-images.md#pinning-a-workspace) for
the request and for how long a pin applies.
