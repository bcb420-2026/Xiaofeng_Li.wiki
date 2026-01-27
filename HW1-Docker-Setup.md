## 1. Summary

The purpose of this journal entry is to document the initial setup of the
development environment for the BCB420 course. Docker is used to ensure a
consistent, reproducible computing environment across all students. This
entry records the installation process, commands used, and issues encountered
during setup for future reference.
- Installed Docker Desktop on macOS
- Pulled the bcb420 base image from Docker Hub
- Successfully launched a container from the image

## 2. Steps Taken

1. Downloaded and installed Docker Desktop from the official Docker website.
2. Started Docker Desktop and verified the Docker daemon was running.
3. Confirmed Docker installation using the version check command.
4. Pulled the BCB420 base image from - Docker base image: `risserlin/bcb420-base-image`
5. Launched an interactive container using and create a new notebook.


## 3. Code

docker run \
  --platform=linux/amd64 \
  -e PASSWORD=changeit \
  --rm \
  -v "$(pwd)":/home/rstudio/projects \
  -p 8787:8787 \

