# Building reproducible software environments for Bioinformatic analyses

## Run our first container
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
