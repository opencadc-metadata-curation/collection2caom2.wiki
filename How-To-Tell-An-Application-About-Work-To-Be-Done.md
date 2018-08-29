The ways to tell this tool the work to be done:

1. provide a file containing the list of file names or observation IDs to process
    1. one file name or observation ID per line
    1. the config.yml file contains the entries 'use_local_files' set to False, and 'task_types' set appropriately. 
    1. the config.yml file features entry says use_file_names: True, if the list is of file names, and use_file_names: False if the list is of observation IDs.
    1. The 'todo' file may provided in one of two ways:
        1. named 'todo.txt' in the working directory, as specified in config.yml, or
        1. as the fully-qualified name with the --todo parameter
1. provide the files to be processed in the working directory
    1. the config.yml file contains the entries 'use_local_files' set to True, and 'task_types' set appropriately.
The store task will update files at CADC1. 