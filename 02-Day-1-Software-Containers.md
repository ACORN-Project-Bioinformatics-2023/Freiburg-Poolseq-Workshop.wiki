# Building reproducible software environments for Bioinformatic analyses

## Run our first container
Sometimes all it takes to run your desired software on the server is to find an already
created container from public databases. We will demonstrate a quick example of that.

1. Log in BOKU server
2. Run the following commands

Go to your home directory
```
cd
```

Create a new directory and get inside it
```
mkdir -p test
cd test
```

Download our first container
```
singularity pull hello-world.sif shub://vsoch/hello-world
```

Expected Output
> INFO:    Downloading shub image
59.8MiB / 59.8MiB [===========================================================================================] 100 % 133.1 KiB/s 0s


Run it
```
singularity run hello-world.sif
```

Output
> RaawwWWWWWRRRR!! Avocado!


## Build our first container
_ATTN: Unfortunately we cannot use BOKU's server to build container, as this requires administrative
 access_

Go to your home directory
```
cd
```

Create a new directory named "container_demo" and get inside it
```
mkdir -p container_demo
cd container_demo
```

Create a new file called “Dockerfile”
```
touch Dockerfile
```

Use the "nano" text editor to edit "Dockerfile"
```
nano Dockerfile
```


Navigate to [https://github.com/lczech/grenedalf](https://github.com/lczech/grenedalf)  
Find out how to install the "grenedalf" package  
Hint: We are looking for instruction related to Ubuntu Linux  

Now let's write the recipe!  
Dockerfiles always start with the "FROM" command which specifies our operating system.
We are going to use the rocker/tidyverse container from [https://rocker-project.org/](https://rocker-project.org/).
It is based on Ubuntu Linux 22.04 and comes with R and tidyverse packages already installed.
```
FROM rocker/tidyverse:4.3.0
```

We will create a working directory and let docker know that this is the place we want to download files.
It's a good time to mention that any line starting with '#' acts as a comment.
```
# Create directory for population genetics software on linux and use it as working directory
RUN mkdir /home/rstudio/software
WORKDIR /home/rstudio/software
```

We will also add a couple of option that are needed by Ubuntu in order to install software without errors. This is because we install software from a script.
```
# Prevent error messages from debconf about non-interactive frontend
ARG TERM=linux
ARG DEBIAN_FRONTEND=noninteractive
```

