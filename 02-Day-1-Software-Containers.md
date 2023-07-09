# Building reproducible software environments for Bioinformatic analyses

> __Objectives__
>
>* Understand how to download software containers available from public repositories.
>* Understand how to install a program on a server without admin access via software containers.
>* Understand how to use ACORN's Pool-Seq pipeline dedicated container

## Run our first container
Sometimes all it takes to run your desired software on the server is to find an already created container from public databases. The [GATK](https://gatk.broadinstitute.org/hc/en-us) program suite and [SMC++](https://github.com/popgenmethods/smcpp) are two software packages that are distributed as ready to run containers. 


You can also search for containers on [Dockerhub](https://hub.docker.com/) or [Biocontainers](https://biocontainers.pro/).

We will demonstrate a quick example of that. 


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
___ATTN: Unfortunately we cannot use BOKU's server to build containers, as this requires administrative
 access___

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
 
1. Dockerfiles always start with the "FROM" command which specifies our operating system.
We are going to use the rocker/tidyverse container from [https://rocker-project.org/](https://rocker-project.org/).
It is based on Ubuntu Linux 22.04 and comes with R and tidyverse packages already installed.
```
FROM rocker/tidyverse:4.3.0
```

2. We will create a working directory and let docker know that this is the place we want to download files.
Any linux command can be used inside our script by inputting the docker command "RUN" before it.

It's a good time to mention that any line starting with '#' acts as a comment.
```
# Create directory for population genetics software on linux and use it as working directory
RUN mkdir /home/rstudio/software
WORKDIR /home/rstudio/software
```

3. We will also add a couple of option that are needed by Ubuntu in order to install software without errors. This is because we install software from a script.
```
# Prevent error messages from debconf about non-interactive frontend
ARG TERM=linux
ARG DEBIAN_FRONTEND=noninteractive
```

4. Alright, off to installing grenedalf:
Thankfully the developers provide instructions for our operating system!

So we add their suggested commands without forgetting to add the docker command "RUN" as prefix
```
# Install dependecies
RUN apt-get install build-essential cmake autoconf automake zlib1g-dev libbz2-dev liblzma-dev libtinfo5
```

```
# Install grenedalf
RUN git clone --recursive https://github.com/lczech/grenedalf.git
RUN cd grenedalf
RUN make
```

Hint: You could add commands together using "&&". You can see an example of this syntax by accessing the Dockerfile (recipe) of the container built for our Pool-Seq analyses, called [poolseq_tools](https://github.com/nikostourvas/poolseq_tools)

5. Finally, in order to make grenedalf run inside our container we also need to add the executable inside a folder that all users can access. There are multiple ways to achieve this, such as:
```
RUN mv /home/rstudio/software/grenedalf/bin/grenedalf /usr/bin/grenedalf
```


Our final Dockerfile should look like this:
```
FROM rocker/tidyverse:4.3.0

# Create directory for population genetics software on linux and use it as working directory
RUN mkdir /home/rstudio/software
WORKDIR /home/rstudio/software

# Prevent error messages from debconf about non-interactive frontend
ARG TERM=linux
ARG DEBIAN_FRONTEND=noninteractive

# Install dependecies
RUN apt-get install build-essential cmake autoconf automake zlib1g-dev libbz2-dev liblzma-dev libtinfo5

# Install grenedalf
RUN git clone --recursive https://github.com/lczech/grenedalf.git
RUN cd grenedalf
RUN make

RUN mv /home/rstudio/software/grenedalf/bin/grenedalf /usr/bin/grenedalf
```

6. Save the file by following nano's instructions on the screen. We will now build the container by typing:
```
# Navigate outside of the current folder
cd ..

# Build container
docker build container_demo
```


# How to use ACORN's container (poolseq_tools)

![container_build_workflow2](https://github.com/ACORN-Project-Bioinformatics-2023/Freiburg-Poolseq-Workshop/assets/23128777/70a0ffee-4358-4d62-975f-354b7111e6cd)

poolseq_tools is hosted on the online repository Dockerhub at [https://hub.docker.com/r/nikostourvas/poolseq_tools](https://hub.docker.com/r/nikostourvas/poolseq_tools)

Currently, version 0.1.17 is the latest. Use it at BOKU's server by typing:
```
singularity build poolseq_tools.sif docker://docker://nikostourvas/poolseq_tools:0.1.17
```

```
singularity shell --bind /home:/mnt poolseq_tools.sif
```
Expected output

>Singularity\>

Alternatively, if the singularity container is already present in "/home/geneticsShare/container_images/poolseq_tools_0.1.x.sif", you can simply type (change version number if necessary):
```
singularity shell /home/geneticsShare/container_images/poolseq_tools_0.1.17.sif
```

Using the above command you will have access to all files in your personal folder on the server. If you also want to have access to the geneticsShare folder while running the container the you should specify it in the command as follows:
```
singularity shell --bind /home/geneticsShare:/mnt /home/geneticsShare/container_images/poolseq_tools_0.1.17.sif
```

You will be able to navigate to geneticsShare folder by typing:
```
cd /mnt
```

You can continue working from terminal as before, but now you will have access to all the software installed in the container. 

For example you can use [TREEMIX](https://bitbucket.org/nygcresearch/treemix/wiki/Home) by typing:
```
treemix
```

>TreeMix v. 1.13
$Revision: 231 $

>Options:
-h display this help
-i [file name] input file
-o [stem] output stem (will be [stem].treeout.gz, [stem].cov.gz, [stem].modelcov.gz)
-k [int] number of SNPs per block for estimation of covariance matrix (1)
-global Do a round of global rearrangements after adding all populations
-tf [file name] Read the tree topology from a file, rather than estimating it
-m [int] number of migration edges to add (0)
-root [string] comma-delimited list of populations to set on one side of the root (for migration)
-g [vertices file name] [edges file name] read the graph from a previous TreeMix run
-se Calculate standard errors of migration weights (computationally expensive)
-micro microsatellite data
-bootstrap Perform a single bootstrap replicate
-cor_mig [file] list of known migration events to include (also use -climb)
-noss Turn off sample size correction
-seed [int] Set the seed for random number generation
-n_warn [int] Display first N warnings