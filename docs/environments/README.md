# Environments

Every PARASOL (formerly DSMLP) and Datahub session runs from a container image,
which sets the software the session starts with. Start here to find out what the
standard images contain, to add packages to your own environment, or to build a
custom image when the software you need installs into the operating system.

| Page | Covers |
|---|---|
| [Standard Images, Tags, and Pinning](standard-images.md) | The standard images, image inheritance, image names and tags, image selection for a session, image updates, and pinning a workspace. |
| [The `parasol-nvidia-dl` Image](parasol-nvidia-dl.md) | What the image contains, differences from `scipy-ml-notebook`, the image name and tags, launching a session, GPU monitoring and profiling, CPU thread limits, image updates, and pinning. |
| [Customizing an Environment](customizing-your-environment.md) | What can be installed, Python packages in a private kernel, R packages, root access and system packages, and recovering a broken environment. |
| [Customizing `parasol-nvidia-dl`](customizing-parasol-nvidia-dl.md) | What can be installed on the `parasol-nvidia-dl` image, choosing an environment, virtual environments with `mkvenv` and `uv venv`, uv projects, conda environments with `micromamba`, image updates, and recovering a broken environment. |
| [uv Projects](uv-projects.md) | What a uv project installs on the `parasol-nvidia-dl` image, setting up a project, the PyTorch pin and the exclude list, syncing, a Jupyter kernel, image updates, rebuilding an environment, and projects on other machines. |
| [Building & Publishing a Custom Image](building-a-custom-image.md) | Choosing a base image, the Dockerfile, building and publishing, course images, and testing a custom image on PARASOL. |
