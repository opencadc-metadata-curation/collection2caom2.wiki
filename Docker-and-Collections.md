# How to Use the Dockerfile in a <collection>2caom2 Repository

In an empty directory, on a host with Docker installed:

1. This is the working directory, so it should probably have some space.

1. Clone the chosen repository into this working directory. Note that where the commands say 'collection', that should be replaced e.g. gem2caom2.

    ```
    git clone https://github.com/opencadc-metadata-curation/collection2caom2.git
    ```

1. Change locations to the cloned repository, and make docker-entrypoint.sh executable.

    ```
    cd ./collection2caom2 && chmod 755 docker-entrypoint.sh
    ```

1. To build the container image, run this:

    ```
    docker build -f Dockerfile -t collection ./
    ```

1. To access the container:

   ```
   docker run -v <cwd>:/usr/src/app --rm -ti collection /bin/bash
   ```

1. The caom2-repo or caom2gen commands described [here](https://github.com/opencadc-metadata-curation/collection2caom2/wiki/How-to-create-an-instance-of-a-CAOM2-Observation-from-a-FITS-File) will work from this environment, without running any pip install commands.

1. If using X509 certificates for authorization with CADC, this container has the 'getCert' functionality required to generate a CADC-compatible proxy. Type 'getCert', and you will be prompted for your CADC username and password. This will generate the proxy '/root/.ssl/cadcproxy.pem'. Use this path as the value for any --cert parameters.

# Basic Docker Cleanup Suggestions

Try the following commands, if Docker images are using too much disk space.

1. To check for stopped containers:

   ```
   docker ps -a
   ```

1. If the previous command returns something like the following:
  
   ```
   b31adce3040f        omm_run_cli         “./docker-entrypoint…”   6 weeks ago         Exited (0) 6 weeks ago                       omm_run_cli
   ```

   Do this to remove stopped containers:

   ```
   docker rm b31adce3040f
   ```

1. To remove orphaned images:

   ```
   docker rmi $(docker images -qf "dangling=true")
   ```

