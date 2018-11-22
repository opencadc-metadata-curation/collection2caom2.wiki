Command-Line Usage:
===================

```
usage: caom2gen [-h] [--cert CERT | -n | --netrc-file NETRC_FILE | -u USER]
                [--host HOST] [--resource-id RESOURCE_ID] [-d | -q | -v] [-V]
                [--dumpconfig] [--ignorePartialWCS] [-o OUT_OBS_XML]
                (-i IN_OBS_XML | --observation collection observationID)
                [--local LOCAL [LOCAL ...]] [--keep]
                [--module MODULE] --blueprint BLUEPRINT [BLUEPRINT ...]
                [--lineage LINEAGE [LINEAGE ...]]

Augments an observation with information in one or more fits files.

optional arguments:
  --blueprint BLUEPRINT [BLUEPRINT ...]
                        list of files with blueprints for CAOM2 construction,
                        in serialized format. If the list is of length 1, the
                        same blueprint will be applied to all file URIs.
                        Otherwise, there must be a blueprint file per file
                        URI.
  --cert CERT           location of your X509 certificate to use for
                        authentication (unencrypted, in PEM format)
  -d, --debug           debug messages
  --dumpconfig          output the utype to keyword mapping to the console
  -h, --help            show this help message and exit
  --host HOST           base hostname for services - used mainly for testing
                        (default: www.cadc-ccda.hia-iha.nrc-cnrc.gc.ca)
  --ignorePartialWCS    do not stop and exit upon finding partial WCS
  -i, --in IN_OBS_XML   input of observation to be augmented in XML
  --keep                keep the locally stored files after ingestion
  --lineage LINEAGE [LINEAGE ...]
                        productID/artifactURI. List of plane/artifact
                        identifiers that will becreated for the identified
                        observation.
  --local LOCAL [LOCAL ...]
                        list of files in local filesystem (same order as uri)
  --module MODULE       if the blueprint contains function calls, call
                        importlib.import_module for the named module. Provide
                        a fully qualified name.
  -n                    use .netrc in $HOME for authentication
  --netrc-file NETRC_FILE
                        netrc file to use for authentication
  --observation collection observationID
                        observation in a collection
  -o, --out OUT_OBS_XML
                        output of augmented observation in XML
  -q, --quiet           run quietly
  --resource-id RESOURCE_ID
                        resource identifier (default
                        ivo://cadc.nrc.ca/fits2caom2)
  -u, --user USER       name of user to authenticate. Note: application
                        prompts for the corresponding password!
  -v, --verbose         verbose messages
  -V, --version         show program's version number and exit
```

Docker:
=======

In an empty directory:

1. Create a file named 'Dockerfile', with this content:

```
FROM python:3.6-jessie
WORKDIR /usr/src/app
COPY ./docker-entrypoint.sh ./docker-entrypoint.sh
RUN pip install cadcdata && pip install astropy && pip install numpy && \
  pip install spherical-geometry
RUN pip install aenum && pip install future
RUN pip install caom2

RUN git clone https://github.com/opencadc-metadata-curation/caom2tools.git && cd caom2tools && \
  git checkout s2234 && pip install -e caom2utils
ENTRYPOINT ["./docker-entrypoint.sh"]
```

2. A file name docker-entrypoint.sh, with this content:

```
#!/usr/bin/env bash
cd caom2utils && caom2gen $@
```

3. Make the file docker-entrypoint.sh executable.

4. To build the container image, run this:

```
docker build -f Dockerfile -t caom2gen-mega ./
```

5. The module mega2caom2.py must be accessible for file operations from the 'docker run' mount location (the part before the ':' in the -v parameter). 

6. To run the application with files on disk, run a command that looks something like this:

```
docker run -v <cwd>:/usr/src/app/caom2utils --rm --name mega -ti caom2gen-mega --local /usr/src/app/caom2utils/MegaPipe.080.156.Z.MP9801.fits.header -o ./x.xml --observation CFHTMEGAPIPE MegaPipe.080.156.Z.MP9801 --blueprint ./megapipe.blueprint --module /usr/src/app/caom2utils/mega2caom2.py --lineage MegaPipe.080.156.Z.MP9801/ad:CFHTSG/MegaPipe.080.156.Z.MP9801.fits
```

7. To run the application without files on disk, run a command that looks something like this:

```
docker run -v  <cwd>:/usr/src/app/caom2utils --rm --name mega -ti caom2gen-mega -o ./x.xml --observation CFHTMEGAPIPE MegaPipe.080.156.Z.MP9801 --blueprint ./megapipe.blueprint --module /usr/src/app/caom2utils/mega2caom2.py --lineage MegaPipe.080.156.Z.MP9801/ad:CFHTSG/MegaPipe.080.156.Z.MP9801.fits 
```
