Welcome to the jondobrowser-build wiki!

# 1. About this project  
**jondobrowser-build** is used to build JonDoBrowser for all operating systems.  
It is based on [tor-browser-build](https://gitweb.torproject.org/builders/tor-browser-build) project.  
It uses RBM (Reproducible Build Manager) to build bit-wise identical packages by checking out the specified release versions of dependent projects and checking their signatures against the provided keyrings.  
For more information on project structure, please refer to this [wiki page](https://github.com/jondos/jondobrowser-build/wiki/How-jondobrowser-build-works).  

# 2. Dependent projects.  
**jondobrowser-build** project depends on 5 other jondobrowser-projects.  
In order to build a new version of JonDoBrowser, the following 5 repositories should be updated respectively.  
For patching these repositories, visit their respective "Patching ..." wiki pages.  
[jondobrowser-torbrowser](https://github.com/jondos/jondobrowser-torbrowser/wiki) is a patched Firefox ESR.  
[jondobrowser-torupdates](https://github.com/jondos/jondobrowser-torupdates/wiki) is used to build update packages based on various versions.  
[jondobrowser-torbutton](https://github.com/jondos/jondobrowser-torbutton/wiki) is a modified version of Torbutton. It controls Tor.  
[jondobrowser-jondobutton](https://github.com/jondos/jondobrowser-torbutton/wiki) is a modified version of Torbutton. It controls JonDo.  
[jondobrowser-tbb-windows-installer](https://github.com/jondos/jondobrowser-tbb-windows-installer/wiki) is used to build JonDoBrowser Windows installer packages that includes JRE installation.

# 3. Dependencies  
Please refer to [README.md](https://github.com/jondos/jondobrowser-build) for more information.  

# 4. Usage  
Just clone this repository to local storage and run the following command.
## Building alpha packages  
```bash
make alpha
```
## Building release packages
```bash
make release
```
This will build alpha/release packages for all OS in alpha/unsigned/$version/ or release/unsigned/$version directory.  

# 5. How to use update service.  
If **jondobrowser-torupdates** is already cloned in `/var/www/`, you can skip this part.  
```bash
cd /var/www/
git clone https://github.com/jondos/jondobrowser-torupdates.git
mv jondobrowser-torupdates torupdates
```
Update the repository to latest version.  
```bash
git pull
```
Copy JonDoBrowser packages to `/var/www/torupdates/htdocs/jondobrowser/7.5a1`. (Version may change.)  
Update server response.  
```bash
./update_responses
```
Generate incremental update packages.  
```bash
./gen_incrementals
```