This wiki page explains how to make a new product release.  
## Build
On build server, check out the latest jondobrowser-build product release and run the following command.  
```
make product
```
This will make product release packages in product/unsigned/unsigned/$Version/ directory.  
current version of product release is 7.5.9.11.  

## Upload packages to download server
Create new directory, $Version, in /var/www/torupdates/htdocs/releases/  
e.g. /var/www/torupdates/htdocs/releases/7.5.9.11  
Copy packages to this directory.  

## Sign packages 
Mac OSX packages and Windows installer files for JDB should be signed with JDB certificate.  
All files on download server should be signed with gpg as well.  
This can be found in this [wiki page](https://github.com/jondos/jondobrowser-misc/tree/master/codesign-jondo).  

## Update download server configuration
Edit /var/www/torupdates/config.yml.  
The following lines show server configuration for product version 7.5.5.54.  
```
channels:
    ...
    product: 7.5.5.54
versions:
    ....
    7.5.5.54:
        platformVersion: 52.4.0
        detailsURL: https://jondobrowser.jondos.de/blog/jondobrowser-released/product/
        incremental_from:
```
For 7.5.9.11, the following lines can be used instead.  
```
channels:
    ...
    product: 7.5.9.11
versions:
    ...
    7.5.9.11:
        platformVersion: 52.5.1
        detailsURL: https://jondobrowser.jondos.de/blog/jondobrowser-released/product/
        incremental_from:
          - 7.5.5.54
```
Please note that 7.5.9.11 is based on different Firefox build.  

## Generate incremental update files
When JDB is built, .mar files are also generated.  
These .mar files are relatively large and are only used when JDB needs to be updated from scratch.  
Normally JDB is updated incrementally, meaning that only small part of JDB will be downloaded and replaced.  
For this reason, we make incremental update files.  
`incremental_from` subsection in the above `config.yml` contains which versions of previous JDB should be incrementally updated.  
Navigate to /var/www/torupdates/ and run the following command.  
```
./generate_incrementals
```
This will generate *incremental.mar files in /var/www/torupdates/htdocs/releases/$Version/ directory.  

## Sign .mar files
When a new update is available and downloaded from server, JDB checks if it has been signed with the correct certificate.  
Only .mar files that are signed with JonDos certificates will be accepted by JDB.  
For this reason, we sign all .mar files with JonDos certificates.  
For signing .mar files, please refer to (sign-mar project)[https://github.com/jondos/jondobrowser-misc/tree/master/sign-mar].  

## Update server response
### Update .xml documents
JDB regularly checks if new update is available, the server will send an .xml file specific for that OS.  
Navigate to /var/www/torupdates/ and rund the following command to update these .xml files.  
```
./update_responses
```
### Update RecommendedVersion information
When JDB is started, it checks its version is among the current JDB version list.  
This version list is contained in https://jondobrowser.jondos.de/blog/RecommendedVersions  
This should be manually updated in /var/www/torupdates/htdocs/blog/RecommendedVersions
### Update changelog
When JDB prompts for an update, it shows an option for the user to check out what features are available for update.  
Currently, there are 2 release channels, one for alpha and one for product.  
Specific changelog files can be found in /var/www/torupdate/htdocs/jondobrowser-released/

The URL is:
https://jondobrowser.jondos.de/blog/jondobrowser-released/product/

## Update `current` directory
/var/www/torupdates/htdocs/releases/current/ contains symlinks to the latest product packages.  
Navigate to /var/www/torupdates/ and run the following command to update these links.  
```
./create_release_links --from-version [new_version] --to-directory current --basedir /var/www/torupdates/htdocs/releases
```
```