Welcome to the jondobrowser-build wiki!

[Website](https://jondobrowser.jondos.de)

[Current release](https://jondobrowser.jondos.de/releases/current/)


# 1. About this project  

**JonDoBrowser** is a browser package that aims to bring the **Tor Browser** security features to all Internet users, regardless if they use an anonymization, VPN, proxy system or not. The main changes to the Tor Browser are:

* JDB introduces a proxy switching button. In its default implementation, you can use it to safely switch between JonDo, Tor an "no proxy". This function can be enhanced to support any arbitrary anonymization, proxy or VPN system and client.

* If a network client supports specific security enhancements (like changing the IP address, or special communication protocol changes), they are included in the brower or - preferably - the add-ons for that special client.

* We use a white labeling for the browser. For that purpose, the name of the browser, the welcome page and the about page texts and links are changed.

The changes to Tor Browser are kept as minimal as possible, in order to not make the browsers distinguishable from one another.

**jondobrowser-build** is used to build JonDoBrowser for all operating systems.  
It is based on [tor-browser-build](https://gitweb.torproject.org/builders/tor-browser-build) project.  
It uses RBM (Reproducible Build Manager) to build bit-wise identical packages by checking out the specified release versions of dependent projects and checking their signatures against the provided keyrings.  
For more information on project structure, please refer to this [wiki page](https://github.com/jondos/jondobrowser-build/wiki/How-jondobrowser-build-works).  

# 2. Dependent projects.  
**jondobrowser-build** project depends on 6 other jondobrowser-prefixed projects.  
In order to build a new version of JonDoBrowser, you need to do 2 things.  
## * First of all, match the versions of 6 components in **jondobrowser-build** to their counter-parts in **tor-browser-build**.  
Go to **tor-browser-build** project's `projects` directory and compare the following components' config with **jondobrowser-build** project's counter-parts.  
### torbrowser -> jondobrowser-torbrowser  
[`firefox`'s config in `tor-browser-build`](https://gitweb.torproject.org/builders/tor-browser-build.git/tree/projects/firefox/config)  
[`firefox`'s config in `jondobrowser-build`](https://github.com/jondos/jondobrowser-build/blob/jondobrowser-7.5/projects/firefox/config)  
### torbutton -> jondobrowser-torbutton
[`torbutton`'s config in `tor-browser-build`](https://gitweb.torproject.org/builders/tor-browser-build.git/tree/projects/torbutton/config)  
[`jondobrowser-torbutton`'s config in `jondobrowser-build`](https://github.com/jondos/jondobrowser-build/blob/jondobrowser-7.5/projects/torbutton/config)  
### jondobutton -> jondobrowser-jondobutton  
[`jondobrowser-jondobutton`'s config in `jondobrowser-build`](https://github.com/jondos/jondobrowser-build/blob/jondobrowser-7.5/projects/jondobutton/config)  
### tbb-windows-installer -> jondobrowser-tbb-windows-installer  
[`tbb-windows-installer`'s config in `tor-browser-build`](https://gitweb.torproject.org/builders/tor-browser-build.git/tree/projects/tbb-windows-installer/config)  
[`jondobrowser-tbb-windows-installer`'s config in `jondobrowser-build`](https://github.com/jondos/jondobrowser-build/blob/jondobrowser-7.5/projects/tbb-windows-installer/config)  
### jondoswitcher -> jondobrowser-jondoswitcher  
### jondolauncher -> jondobrowser-jondolauncher
  
If some of the above versions don't match, first change them in config files, and then you will need to go through the patching steps described below for those projects.

## * Next, the following 5 repositories should be updated to their respective versions.  
For patching these repositories, visit their respective "Patching ..." wiki pages.  
[jondobrowser-torbrowser](https://github.com/jondos/jondobrowser-torbrowser/wiki) is a patched Firefox ESR.  
[jondobrowser-torupdates](https://github.com/jondos/jondobrowser-torupdates/wiki) is used to build update packages based on various versions.  
[jondobrowser-torbutton](https://github.com/jondos/jondobrowser-torbutton/wiki) is a modified version of Torbutton. It controls Tor.  
[jondobrowser-jondobutton](https://github.com/jondos/jondobrowser-torbutton/wiki) is a modified version of Torbutton. It controls JonDo.  
[jondobrowser-tbb-windows-installer](https://github.com/jondos/jondobrowser-tbb-windows-installer/wiki) is used to build JonDoBrowser Windows installer packages that includes JRE installation. 

[jondobrowser-misc](https://github.com/jondos/jondobrowser-misc) contains helper scripts that are not necessary for the build, but make maintenance and updates easier. The repository is private, as it contains intellectual property.


# 3. Dependencies  
Please refer to [README.md](https://github.com/jondos/jondobrowser-build) for more information.  
## Note: When building jondobrowser yourself, please keep in mind that this project depends on latest runc.  
`sudo apt-get install runc` currently installs runc 1.0.0-rc2-dev.(As of October 2017)  
You need runc 1.0.0-rc4-dev or later version to build jondobrowser.  
### How to install latest runc from source.  
Install go1.9.  
Download latest runc from [here](https://github.com/opencontainers/runc/releases).  
Follow the [instructions](https://github.com/opencontainers/runc/blob/master/README.md) to build and install runc.  

# 4. Usage  
Just clone this repository to local storage and run the following command.  
## Specifying which version to build
You can check out available versions from [here](https://github.com/jondos/jondobrowser-build/releases).  
If you want to build JonDoBrowser-7.5a1.1 (alpha version), first check out build scripts for that version.  
```bash
git checkout jondobrowser-7.5a1.1
```
This tag contains build scripts for JonDoBrowser-7.5a1.1. It is configured to use specific versions of the following 7 dependent projects.  
**`jondobrowser-torbrowser`** : jondobrowser-52.2.0esr-7.5-1-build2  
**`jondobrowser-torbutton`** : 1.9.7.4jondo1  
**`jondobrowser-jondobutton`** : 1.9.7.4jondo1  
**`jondobrowser-jondolauncher`** : 0.2.10.5-jondo
**`jondobrowser-jondoswitcher`** : 0.1.3-jondo
**`jondobrowser-tbb-windows-installer`** : v0.3.1-jondo  
For update service, it should use the following version of `jondobrowser-torupdates`.  
**`jondobrowser-torupdates`** : jondobrowser-7.5a1.1  
  
## Building alpha packages  
```bash
make alpha
```
## Building product packages
```bash
make product
```
This will build alpha/product packages for all OS in alpha/unsigned/$version/ or product/unsigned/$version directory.  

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
Copy JonDoBrowser packages to `/var/www/torupdates/htdocs/jondobrowser/7.5a1.1`. (Version may change.)  
Generate incremental update packages.  
```bash
./gen_incrementals
```
Update server response.  
```bash
./update_responses
```