There are two supported mechanisms for providing credentials to collection2caom2 pipelines. These credentials allow the user to read, write, and delete CAOM2 observations using CADC services, and read file header metadata and files 
from data:
* netrc credentials
* X509 proxy credentials

1. netrc credentials requires a file with content that looks like the following:

   ```
   machine sc2.canfar.net login canfarusername password canfarpassword
   ```
   1. Replace sc2.canfar.net with the hostname for the service that requires 
   credentials.
   
   1. Replace canfarusername and canfarpassword with your CADC username and 
   password values.

   1. The permissions for this file must be 600 (owner rw only).
   
   1. The man page for netrc:
   https://www.systutorials.com/docs/linux/man/5-netrc/
   
   1. The name and location of this file may be changed by modifying the 
   netrc_filename entry in the config.yml file. This entry requires a 
   fully-qualified pathname.

1. X509 Proxy Credentials - 