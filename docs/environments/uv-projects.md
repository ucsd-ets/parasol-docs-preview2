# uv Projects

Set up a uv project on the `parasol-nvidia-dl` image so that it uses the
image's PyTorch instead of installing a second copy in your home directory.
The setup saves that space at a cost: it ties the project to this image, and
the project needs a change before it runs on another machine. IT Services (ITS)
can give only limited support for uv projects.

| At a glance | |
|---|---|
| Works on | The `parasol-nvidia-dl` image |
| Saves | 3 to 5 GB for PyTorch in each project |
| Costs | The project needs a change before it runs on another machine |
| Setup | `mkvenv .venv`, a PyTorch pin, and an exclude list |

## What a Project Installs

A uv project lists its dependencies in `pyproject.toml`, locks them in
`uv.lock`, and keeps its environment in `.venv` in the project directory.
`uv add` and `uv lock` choose versions from PyPI alone, for every package the
project lists and every package those depend on. They do not count the
packages the image already has, so by default a project installs its own
copies of them.

The setup in [Setting Up a Project](#setting-up-a-project) avoids those
copies. The table gives what each kind of dependency installs by default, and
what it installs with the setup.

| The project lists | What `uv` installs by default | With the setup |
|---|---|---|
| A package the image lacks | That package. A package it depends on is installed again, at the newest version, when the image has an older one | That package. No second copy of a package it depends on, when you also hold that package at the image's version |
| A package the image has, such as `pandas` | The newest version, in place of the image's, when the two differ | Nothing, when you also hold the package at the image's version. See [Other Packages the Image Has](#other-packages-the-image-has) |
| `torch` at the image's version | NVIDIA's CUDA libraries a second time, about 3 GB | Nothing |
| `torch` at any other version, or a package that depends on `torch`, such as `lightning` | A second PyTorch with its own CUDA libraries, about 5 GB | Nothing for PyTorch, which stays the image's. A project that needs another PyTorch version cannot use the setup |

The saving has two costs. The setup is specific to this image, so the project
no longer runs unchanged on another machine. Its settings also name the
image's versions, and must change when the image's versions do. See
[Projects on Other Machines](#projects-on-other-machines) for the first and
[After an Image Update](#after-an-image-update) for the second.

A project's packages are stored in `.venv`, in the project directory, and in
the `uv` cache, `~/.cache/uv`. Both count against your storage quota. See
[Workspace and Personal Quotas](../workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas).
To add packages without a project, see
[Virtual Environments](customizing-parasol-nvidia-dl.md#virtual-environments).

## Setting Up a Project

Three things keep a project on the image's PyTorch: the image's packages
recorded in the project's environment, PyTorch pinned to the image's version,
and the image's placeholder packages for NVIDIA's libraries left out.

1. **Create or open the project**
   `uv init` makes a new project. For a project you already have, change to
   its directory instead.

    ```bash
    uv init myproject
    cd myproject
    ```

2. **Record the image's packages**
   Run this before `uv add`, `uv sync`, or `uv run`:

    ```bash
    mkvenv .venv
    ```

    It makes the project's environment, `.venv`, and records every image
    package in it as already installed.

3. **Find the image's versions**
   The first command prints the image's PyTorch packages. The second prints
   its placeholder packages for NVIDIA's libraries, whose versions end in
   `+system`.

    ```bash
    uv pip freeze --system -q | grep -E '^(torch|torchvision|torchaudio)=='
    uv pip freeze --system -q | grep -F '+system'
    ```

    In the `2027.1` build, they print:

    ```text
    torch==2.14.1
    torchaudio==2.11.1
    torchvision==0.29.1
    cuda-toolkit==13.0.3+system
    nvidia-cudnn-cu13==9.24.0.43+system
    nvidia-cusparselt-cu13==0.8.1+system
    nvidia-nccl-cu13==2.30.7+system
    nvidia-nvshmem-cu13==3.4.5+system
    ```

4. **Add the settings**
   Add this table to `pyproject.toml`, with the versions and the package names
   your session printed. If the file already has a `[tool.uv]` table, add the
   two settings to it.

    ```toml
    [tool.uv]
    constraint-dependencies = [
        "torch==2.14.1",
        "torchvision==0.29.1",
        "torchaudio==2.11.1",
    ]
    exclude-dependencies = [
        "cuda-toolkit",
        "nvidia-cudnn-cu13",
        "nvidia-cusparselt-cu13",
        "nvidia-nccl-cu13",
        "nvidia-nvshmem-cu13",
    ]
    ```

5. **Add packages**
   With the settings in place, this command installs `lightning` and the
   packages it needs that the image lacks, and keeps the image's PyTorch:

    ```bash
    uv add lightning
    ```

    For a project that already lists its packages, run `uv lock` and then
    `uv sync --inexact` instead.

6. **Run the project**
   `uv run` runs a command in the project's environment, with the image's
   packages and the project's own:

    ```bash
    uv run python train.py
    ```

> [!WARNING]
> **Run `mkvenv .venv` first**
> In a project with no `.venv`, a `uv` command that syncs, such as `uv run`,
> makes an empty environment and installs its own copy of every package the
> project needs, PyTorch included.

## How the Settings Work

`uv` installs a package only when the project's environment does not already
have the version the lockfile names. `mkvenv .venv` records the image's
packages in the environment as installed. The two settings make the lockfile
name what the image has.

### The PyTorch Pin

`constraint-dependencies` holds a package at one version whenever the project,
or a package it depends on, needs that package. It does not add the package to
the project. With `torch` held at the image's version, the image's copy meets
the need, and `uv` installs no other.

Pin `torchvision` and `torchaudio` the same way, because the image's copies are
built for the image's PyTorch.

Use the versions `uv pip freeze` prints. PyTorch's own `torch.__version__` adds
a suffix, as in `2.14.1+cu130`, and `uv` finds no PyTorch release with that
version.

### The Exclude List

The image has NVIDIA's libraries in its CUDA layer. Its Python records them as
placeholder packages, which hold no libraries and whose versions end in
`+system`. PyPI's PyTorch depends on packages that carry those libraries, and a
project replaces the placeholders with them, about 3 GB, even with PyTorch
pinned.

`exclude-dependencies` leaves the named packages out of the project. List every
placeholder package by name, without a version.

Use the two settings together. The exclude list alone leaves PyTorch unpinned,
and the project then installs the newest PyTorch, with NVIDIA packages the list
does not name.

`uv` reads both settings only from the `pyproject.toml` at the top of the
project, not from a `uv.toml` file.

### Other Packages the Image Has

`constraint-dependencies` holds any other image package the same way. For
example, `uv add plotnine` replaces the image's `pandas` and `statsmodels` with
newer copies, unless the list holds both at the image's versions:

```bash
uv pip freeze --system -q | grep -E '^(pandas|statsmodels)=='
```

### A Project That Needs Another PyTorch Version

With the pin in place, `uv` stops when the project, or a package it depends on,
needs a PyTorch version other than the image's. It reports
`No solution found when resolving dependencies` and names the two requirements
that conflict, such as `torch>=2.15` and `torch==2.14.1`.

Such a project cannot use the image's PyTorch. Remove both settings, and the
project installs its own PyTorch, about 5 GB.

## Syncing a Project

Sync with `uv sync --inexact`. A plain `uv sync` removes every package the
lockfile does not list, and with them the record of the image's packages.
`uv run` keeps the record. After a plain `uv sync`, run `mkvenv .venv` again.

## Jupyter Kernel for a Project

Register the project's environment as a Jupyter kernel once:

*Run in the project directory*
```bash
uv run python -m ipykernel install --user --name myproject --display-name "Python (myproject)"
```

Refresh the JupyterLab page. **Python (myproject)** then appears in the
launcher, and a notebook on that kernel imports the project's packages and the
image's.

## After an Image Update

A project's environment brings its own record of the image's packages up to
date. The first `uv` command after an image update runs `mkvenv` on `.venv`
again and, in a terminal, prints lines that begin `mkvenv:` and name both
builds. See
[After an Image Update](customizing-parasol-nvidia-dl.md#after-an-image-update)
for the other ways an environment starts.

The settings in `pyproject.toml` do not update themselves. An image update can
change the image's PyTorch version and its placeholder packages, and the pins
and the exclude list must then change to match.

> [!WARNING]
> **A stale pin installs a second PyTorch**
> After an update that changes the image's PyTorch version, the first `uv run`
> or `uv sync` in a project still pinned to the earlier version downloads that
> version into the project, more than 1 GB, without asking. That copy has no
> NVIDIA libraries of its own and loads the image's.

### Updating the Settings

Update the settings before the project's first `uv run` or `uv sync` on the
new build.

1. **Find the new versions**
   Run the two `uv pip freeze` commands in
   [Setting Up a Project](#setting-up-a-project) again. They read the image's
   own Python and change nothing in the project.

2. **Update the settings**
   Change the pins and the exclude list in `pyproject.toml` to match what the
   commands print.

3. **Lock and sync**
   `uv lock` applies the new pins to the lockfile:

    ```bash
    uv lock
    uv sync --inexact
    ```

If the project has already installed the earlier PyTorch, update the settings,
run `uv lock`, and then rebuild the environment. `uv sync --inexact` alone
downloads another copy, at the new version. See
[Rebuilding a Project's Environment](#rebuilding-a-projects-environment).

### A Fixed Image for a Project

An image that does not change needs no new settings. To keep a project on one
build, launch its sessions with a dated tag, and move the tag and the settings
together. See [Pinning](parasol-nvidia-dl.md#pinning).

## Rebuilding a Project's Environment

Adding the settings does not free the space a project has already used for a
second PyTorch or for NVIDIA's libraries. `uv sync --inexact` leaves the NVIDIA
packages in place, and replaces a second PyTorch with another copy at the
pinned version. Rebuild the environment to free the space, or to replace an
environment that no longer works.

1. **Delete the environment**
   Run this in the project directory:

    ```bash
    rm -rf .venv
    ```

2. **Record the image's packages**
   Make the environment again:

    ```bash
    mkvenv .venv
    ```

3. **Sync**
   Install what the project needs and the image lacks:

    ```bash
    uv sync --inexact
    ```

4. **Empty the cache**
   The `uv` cache keeps a copy of each package `uv` has installed. Emptying it
   frees that space, and your projects and environments keep working:

    ```bash
    uv cache clean
    ```

## Projects on Other Machines

The two settings are part of `pyproject.toml`, so they go wherever the project
goes. On a machine without the image's NVIDIA libraries, `uv sync` succeeds and
installs PyTorch without them. `import torch` then fails with a `ValueError`
that begins `libcublasLt.so.*[0-9] not found in the system path`.

To run the project on such a machine, remove both settings from that copy and
run `uv lock`. The project then installs NVIDIA's libraries with PyTorch. A
project that must stay the same in both places leaves the settings out, and
installs its second copy on this image.
