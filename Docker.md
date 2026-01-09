- Installed Docker Desktop on macOS
- Pulled the bcb420 base image from Docker Hub
- Successfully launched a container from the image


docker run \
  --platform=linux/amd64 \
  -e PASSWORD=changeit \
  --rm \
  -v "$(pwd)":/home/rstudio/projects \
  -p 8787:8787 \

