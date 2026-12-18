# Customizing `parasol-nvidia-dl`

Add Python packages for your own use on the `parasol-nvidia-dl` image with
`mkvenv`, a uv project, or `micromamba`, without building a custom image. The
image's own Python is read-only, so everything you install goes into an
environment in your home directory. On a standard image, see
[Customizing an Environment](customizing-your-environment.md) instead.

## What Can Be Installed

| Change | Possible without a custom image |
|---|---|
| Add a Python package for your own use | Yes, into an environment in your home directory. See [Choosing an Environment](#choosing-an-environment) |
| Use another version of a package the image has | Yes. Inside an environment, the copy you install replaces the image's |
| Install into the image's own Python | No. It is read-only |
| Add a JupyterLab extension | No. Extensions come from the image |
| Add a system package (`apt-get`, a compiler, a system utility) | No. A custom image is needed. See [Root Access and System Packages](customizing-your-environment.md#root-access-and-system-packages) |

See [The `parasol-nvidia-dl` Image](parasol-nvidia-dl.md) for what the image
already includes.

### The Image's Read-Only Python

Outside an environment, `pip install` stops with this message, with or without
`--user`:

*Message from `pip install` in the image's Python*
```text
error: externally-managed-environment

× This environment is externally managed
╰─> This image's Python is read-only. Install packages into a venv instead:
    mkvenv ~/venvs/NAME     (a venv that already has the image's packages)
    uv venv ~/venvs/NAME    (an empty venv)
    then: source ~/venvs/NAME/bin/activate
```

The message goes on to name `--break-system-packages`. That option does not
work either, because you cannot write to the image's Python.

## Choosing an Environment

Packages you install go into one of four kinds of environment, which differ in
size and in how far IT Services (ITS) supports them.

| Environment | Starts with the image's packages | Size | After an image update | ITS support |
|---|---|---|---|---|
| A virtual environment made with `mkvenv` | Yes | About 8 MB, plus what you install | Updates itself when a kernel starts, you activate it, or a `uv` command uses it | Yes |
| A uv project | Yes, after `mkvenv .venv`, but its lockfile does not count them | 3 to 5 GB more for PyTorch, unless the project is set up as in [uv Projects](uv-projects.md) | Updates itself at the next `uv` command. Its settings do not. See [After an Image Update](uv-projects.md#after-an-image-update) | Limited |
| An empty virtual environment made with `uv venv` | No | About 5 GB with PyTorch | Not checked. It keeps working while the image stays on Python 3.13 | Yes |
| A conda environment made with `micromamba` | No | About 600 MB with Python, NumPy, and `ipykernel` | Not affected | Limited |

Every one of them is stored in your home directory and counts against its
quota. See
[Workspace and Personal Quotas](../workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas).

`uv` keeps one copy of each package file in its cache, `~/.cache/uv`, and links
that copy into each environment, so a second environment with the same packages
takes almost no more space. `uv cache clean` empties the cache and leaves your
environments working.

## Virtual Environments

`mkvenv` makes a virtual environment that reuses every package the image has,
PyTorch included, without copying them. It records each image package in the
environment as already installed, at the image's version, so `uv` and `pip`
download only what the image lacks.

### Creating an Environment with `mkvenv`

1. **Open a terminal**
   In JupyterLab, select **File → New → Terminal**. In a command-line session,
   use the shell the launch opens.

2. **Create the environment**
   `mkvenv` takes the path of the environment to make:

    ```bash
    mkvenv ~/venvs/myproject
    ```

    It prints the number of image packages the environment reuses, and the
    command that activates it.

3. **Activate the environment**
   After this command, `python`, `pip`, and `uv` act on the environment:

    ```bash
    source ~/venvs/myproject/bin/activate
    ```

4. **Install packages**
   `pip install` works as well as `uv pip install`:

    ```bash
    uv pip install polars
    ```

    Installing a package the image already has, at the image's version,
    downloads nothing.

5. **Register a Jupyter kernel**
   Run this once for each environment, while it is activated:

    ```bash
    python -m ipykernel install --user --name myproject --display-name "Python (myproject)"
    ```

6. **Select the kernel**
   Refresh the JupyterLab page. **Python (myproject)** then appears in the
   launcher, and under **Kernel → Change Kernel…** in an open notebook.

A notebook on that kernel can import the packages you installed and every
package the image has. A notebook on the default kernel,
**Python 3 (ipykernel)**, is not affected by anything in the environment.

Do not start JupyterLab from an activated environment, because its `jupyter`
command cannot find JupyterLab's files. Select the environment's kernel in the
session's own JupyterLab.

### Changing a Package the Image Includes

Installing a different version of a package the image has puts a copy of that
version in the environment, and the environment uses that copy. Nothing you
install changes the image or the default kernel.

Change `torch`, `torchvision`, and `torchaudio` together. The image's
torchvision and torchaudio are built for the image's PyTorch. Installing a
later PyTorch version alone keeps the image's torchvision, because torchvision
accepts any later PyTorch version. A PyTorch version you install brings its own
copy of NVIDIA's CUDA libraries, and takes about 5 GB.

Keep `ipywidgets`, `ipympl`, and `plotly` at the image's versions. They draw
through JupyterLab extensions, which come from the image and not from the
environment. Another version can install without an error and then not display.

### Requirements Files

`uv pip freeze` in an environment made with `mkvenv` lists every image package,
including placeholder packages whose versions end in `+system`. Its output is
not a requirements file for another machine. List the packages you installed
instead.

### Empty Environments with `uv venv`

`uv venv` makes a virtual environment with none of the image's packages, for
work whose packages conflict with the image's:

```bash
uv venv ~/venvs/myproject
```

The environment uses the image's Python 3.13, and every package you install
into it is its own copy. PyTorch installed there brings its own CUDA libraries,
about 5 GB, as TensorFlow does.

To use the environment as a Jupyter kernel, install `ipykernel` into it, then
register it:

```bash
source ~/venvs/myproject/bin/activate
uv pip install ipykernel
python -m ipykernel install --user --name myproject --display-name "Python (myproject)"
```

## uv Projects

A uv project lists its dependencies in `pyproject.toml`, locks them in
`uv.lock`, and keeps its environment in `.venv` in the project directory. ITS
can give only limited support for uv projects.

A project does not count the image's packages when it chooses what to install,
so it needs its own setup on this image: `mkvenv .venv` before its first
`uv add`, `uv sync`, or `uv run`, PyTorch pinned to the image's version, and
the image's placeholder packages for NVIDIA's libraries left out. The setup
saves the space, and ties the project to this image: the project needs a change
before it runs on another machine.

> [!WARNING]
> **A project can install a second PyTorch**
> Without that setup, a project that lists `torch`, or a package that depends
> on it, installs 3 to 5 GB into your home directory. See
> [uv Projects](uv-projects.md) for the setup.

To add packages on top of the image's PyTorch without a project, use a virtual
environment made with `mkvenv`. `uv pip install` there leaves the image's
PyTorch in place.

## Conda Environments with `micromamba`

`micromamba` builds conda environments, for a project that ships an
`environment.yml` or needs a package that only conda has. It takes the same
commands and files as `conda` for creating and using environments. The image
has no `conda` or `mamba` command. ITS can give only limited support for conda
environments.

```bash
micromamba env create -f environment.yml
micromamba activate myenv
python -m ipykernel install --user --name myenv --display-name "Python (myenv)"
```

The last command registers the environment as a Jupyter kernel, and needs
`ipykernel` among the environment's packages.

### Conda Channels

`micromamba` on this image uses the conda-forge channel only. An
`environment.yml` that lists the `defaults` channel gets conda-forge instead,
because Anaconda's own channels need a paid license at an organization of UC
San Diego's size.

### Conda Storage

Conda environments are stored in `~/micromamba/envs`, and downloaded packages
in `~/micromamba/pkgs`. A conda environment shares nothing with the image: it
has its own Python and its own libraries, so PyTorch installed there brings its
own CUDA libraries. `micromamba clean --all` empties the package cache, and
`micromamba env remove -n myenv` deletes an environment.

## After an Image Update

An environment that `mkvenv` set up, a project's `.venv` included, records
which image build its packages came from. It compares that record with the
running image each time its Python starts.

| How the environment starts | After an image update |
|---|---|
| A Jupyter kernel | `mkvenv` runs again on the environment, and the kernel starts |
| `source ~/venvs/myproject/bin/activate` | `mkvenv` runs again on the environment, and prints what it changed |
| A `uv` command that uses the environment, such as `uv pip install` or `uv run` | `mkvenv` runs again on the environment, and the command goes on |
| Its `python`, or a command installed in it, without activating first | Stops with a message that names the fix |

*Example message*
```text
mkvenv: /home/jsmith/venvs/myproject doesn't match this container image's Python packages (it was set up on a different or older image).
mkvenv:   venv set up on:  ghcr.io/ucsd-ets/parasol-nvidia-dl:2027.1 (git 2eb108dfada8, built 2026-12-18T15:07Z)
mkvenv:   image running:   ghcr.io/ucsd-ets/parasol-nvidia-dl:2027.2 (git 0a1b2c3d4e5f, built 2027-03-19T17:42Z)
mkvenv: fix it with: mkvenv /home/jsmith/venvs/myproject   (or set MKVENV_NO_CHECK=1 to run anyway)
```

Run the `mkvenv` command the message names. Setting `MKVENV_NO_CHECK=1` skips
the check and runs the environment as it is. A uv project's settings do not
update with its environment. See
[After an Image Update](uv-projects.md#after-an-image-update).

### Packages You Installed

`mkvenv` leaves the packages you installed in place. A compiled package you
installed was built against the image build that was current then. If it stops
working after an update, install it again.

### A New Python Version

Environments keep working through image updates while the image stays on
Python 3.13. An environment cannot run on an image with a later Python version,
such as 3.14. `mkvenv` and `activate` then print the command that replaces it:

```bash
mv ~/venvs/myproject ~/venvs/myproject.old && mkvenv ~/venvs/myproject
```

The new environment has only the image's packages, so install your own again.

## Recovering a Broken Environment

### Rerunning `mkvenv`

`mkvenv ~/venvs/myproject` on an existing environment brings its record of the
image's packages up to date, and leaves the packages you installed in place.
Run it when the environment reports that it does not match the image, and after
a plain `uv sync`.

### Starting Over

Delete the environment and make it again:

```bash
rm -rf ~/venvs/myproject
mkvenv ~/venvs/myproject
```

For a project, see
[Rebuilding a Project's Environment](uv-projects.md#rebuilding-a-projects-environment).

The kernel you registered still works, because it names the environment's
path. To remove a kernel you no longer use, run
`jupyter kernelspec remove myproject`.

### The Default Kernel

The default kernel, **Python 3 (ipykernel)**, keeps working when an environment
is broken, because nothing you install changes the image's Python. Run the same
code on it to find out whether a problem is in the environment.

### Packages in `.local`

This image does not load Python packages from `~/.local`: not in its own
Python, in a virtual environment, or in a conda environment. Packages that a
`pip install` on a standard image left there do not affect it. If an import
that works on a standard image fails here with `ModuleNotFoundError`, install
that package into a virtual environment.

### Support for Personal Environments

ITS supports virtual environments made with `mkvenv` and with `uv venv`. ITS
can give only limited support for uv projects and for conda environments made
with `micromamba`. See
[Support for Personal Customizations](customizing-your-environment.md#support-for-personal-customizations)
for what support covers.
