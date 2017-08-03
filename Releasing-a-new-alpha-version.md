Let us suppose we want to release a new alpha version 7.5a1.2.  
Current alpha version is 7.5a1.1.  
We now take the following steps to release 7.5a1.2.  

# Local workspace  
## Update versions of dependent repositories.  
7.5a1.2 contains updated versions (1.9.7.4jondo2) of `jondobutton` and `torbutton`.  
### Go to these repositories and check if the new updated version is tagged.  
In this case, the tagname should be `1.9.7.4jondo2-jondo`.  
### Update `config` files.  
Go to `jondobrowser-build/projects/jondobutton/config` and update `version` to `1.9.7.4jondo2`.  
Go to `jondobrowser-build/projects/torbutton/config` and update `version` to `1.9.7.4jondo2`.  

## Update browser version.
Go to `jondobrowser-build/rbm.conf` and update `torbrowser_version` to `7.5a1.2`.  

## Update Changelog
Go to `jondobrowser-build/ChangeLog.txt` and prepend appropriate change logs.  
For editing change log, please refer to [this page](https://github.com/jondos/jondobrowser-build/wiki/How-to-update-changelog-in-about:tbupdate#editing-changelog).  

# Remote workspace (Update Server)
## Build 7.5a1.2.  
Pull the latest changes from `jondobrowser-build` to your remote workspace.  
If there are previous build outputs in your current `jondobrowser-build` directory, and if only `jondobutton` is updated, we don't need to build the whole project from scratch.  
We will only need to rebuild those updated projects.  
Navigate to `jondobrowser-build/git_clones` and remove `jondobutton` directory.  
Navigate to `jondobrowser-build/out` and remove `jondobutton`, `firefox`, `tor-browser` directory.  

## Update server response.
Copy newly built packages from `jondobrowser-build/alpha/unsigned/7.5a1.2` to `/var/www/torupdates/htdocs/jondobrowser/7.5a1.2/`. (Before copying you may need to code sign the packages.)  
### Modify `rbm.conf`
Edit `/var/www/torupdates/config.yml`.  
Go to `channels` section and update `alpha` version to 7.5a1.2.  
Go to `versions` section and update version to 7.5a1.2.  
Go to `incremental_from` subsection and append previous version, 7.5a1.1.  
### Update response *.xml and *.mar.
Navigate to `/var/www/torupdates/` and run the following scripts.  
```
./gen_incrementals
./update_responses
```

## Update version check response.
Navigate to `/var/www/torupdates/htdocs/blog/` and modify `RecommendedVersions`.
```
[
"7.5a1.2"
]
```