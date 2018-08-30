config.yml is configuration information for the 'collection'2caom2 repositories in this organization. It contains:

* working directory - this is the WORKDIR value on the container. It can change based on a Dockerfile directive, or the docker run command.
* netrc_filename - this is the name of the netrc file supplied to the container. It must be a fully-qualified name.
* resource_id - this identifies which service to use for metadata storage. 'ivo://cadc.nrc.ca/sc2repo' is the default, and will result in entries written to sc2.canfar.net. 'ivo://cadc.nrc.ca/caom2reop' is for modifying the content of production collections.
* todo_file_name - this is the name of the file containing the list of file ids to process
* use_local_files
    * When False, this will retrieve metadata and data from CADC. 
    * When True:
        * the application will look for files ending in .fits or .fits.gz in the working directory. 
        * the md5 checksum for the local file will have to match the md5 checksum for the file stored at CADC. This check is done for the 'store', 'ingest', and 'modify' task types.
* logging_level - set it to one of DEBUG, INFO, WARN, ERROR, depending on how much output you'd like
* log_to_file - set it to True if you want an obs_id.log file for each work item
* log_file_directory - set a fully qualified value - log and footprint files will be written here.
* success_log_file_name - the filename where successes are written, default is 'success_log.txt'. This file is written in the log_file_directory.
* failure_log_file_name - the filename where failures are written, default is 'failure_log.txt'. This file is written in the log_file_directory.
* retry_file_name - the filename where observation ids are written if there was a failure in omm_run for the entry. This file is written to the log_file_directory, if use_local_files is set to True. Otherwise, see the failure_log_file_name, which includes file names for failures.
* stream - set it to 'raw', I think, if using the Task Type 'store'
* task_types - this controls the work that gets done by the application. The possible options are: 'scrape', 'store', 'ingest', 'modify', 'augment', 'visit'.
    * use 'scrape' by itself when you want to test CAOM model observation creation - the output will be written to the working directory
    * use 'scrape', 'modify' when you want to test any model observation augmentation that requires access to the file on disk (e.g. preview generation, footprint generation, time bounds, depending on collection) locally as well
    * use 'store', 'ingest', 'modify' with use_local_files set to True, when you want to store data to CADC from the working directory, as well as create the CAOM model observations, and augment them
    * use 'ingest', 'modify' with use_local_files set to True, when the data is already at CADC, but you want to update something in the metadata for the records
    * use 'ingest', 'modify' with use_local_files set to False, when you need to update existing records at CADC
    * use 'augment' with use_local_files set to False, when you need to update existing records at CADC. Implementation details - this is different from 'ingest' because:
        * it will not delete an existing record from the CAOM2 repository, 
        * it uses the client library implementations, as opposed to executing the caom2-repo and cadc-data command line applications, and 
        * it uses proxy certificates, so the netrc_filename entry is ignored.
    * use 'store' to update files at CADC, without updating any of the associated metadata
    * use 'visit' to retrieve existing CAOM observation records, update their content without access to data or metadata, and store the result back
* features: this defines which features will be supported by the application. By default, all features are turned on (set to True). Possible features are:
    * use_clients - when True, uses a proxy certificate for authentication and authorization for any invocation of CADC services, and uses the client library implementations.
    * use_file_names - when True, the todo.txt file will be expected to contain file names. When False, the todo.txt file will be expected to contain observation ID values.
    * run_in_airflow - when True, will expect proxy certificate content as a command-line parameter, and does 'collection'_run_single. When False, the command-line parameter for the proxy certificate is expected to be a path to a file.
    * supports_composite - when False, will only generate Simple Observations.

# For example:
   ```
   working_directory: /usr/src/app
   # the netrc_filename value must be a fully-qualified name
   netrc_filename: /usr/src/app/test_netrc
   # operational value is ivo://cadc.nrc.ca/caom2repo
   resource_id: ivo://cadc.nrc.ca/sc2repo
   todo_file_name: todo.txt
   # values True False
   use_local_files: False
   # values DEBUG INFO WARN ERROR
   logging_level: DEBUG
   # values True False
   log_to_file: False
   # fully qualified name for a directory to write log files
   log_file_directory: /usr/src/app/logs
   # ad stream value - sorry
   stream: raw
   # how to control the work that gets done
   # possible values are:
   # - scrape - read the headers, write out the xml - kind of a test mode
   # - store - calls cadc-data to put a file from local storage (use_local_files must be set to True)
   # - ingest - read the headers, write the xml to the endpoint found by resource_id
   # - modify - create a footprint and previews for an existing CAOM model record
   #
   # these combinations have been tested:
   # scrape => with use_local_files set to True
   # scrape, modify => with use_local_files set to True, will not write to service
   #
   # store, ingest, modify => with use_local_files set to True
   # ingest, modify => with use_local_files set to True
   #
   # ingest, modify => with use_local_files set to False
   #
   task_types: 
     - ingest
     - modify
   features:
     supports_composite: False
     run_in_airflow: False
     use_file_names: False
   ```
