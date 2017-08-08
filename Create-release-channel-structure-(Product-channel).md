This project combined with `jondobrowser-torupdates` project can be used to create a new release channel.  
In this wiki page, we are going to create **product** channel.  
When we develop JonDoBrowser, we mainly work on **alpha** channel.  
Hence, the default channel is **alpha** channel.  
When a new release is ready, we push this changes to **product** channel and make announcement.  
  
## Building a **product** release  
If this is the first time to create **product** channel, we need to make a new branch to this project and push the changes into it, so that different versions of **product** and **alpha** are not mixed.  
```
git checkout jondobrowser-7.5a1-branch
git checkout -b jondobrowser-7.5-branch [commit_hash/tag]
```
Please make sure to use the correct version name when creating a new branch.  
In convention, we make `product` branch out of `alpha` branch when all reported bugs are fixed and hence we do not add `a` in version part when naming the new `product` branch.  
  
### Update version information
JonDoBrowser **alpha** versioning conventions are **[Torbrowser major version number].[Torbrowser minor version number][Torbrowser build type][Torbrowser build number].[JonDoBrowser Update number]**.  
E.g., JonDoBrowser 7.5a1.1 is first release version based on Torbrowser 7.5a1.  
JonDoBrowser **product** versioning conventions are **[Torbrowser major version number].[Torbrowser minor version number].[Torbrowser build number].[JonDoBrowser Update number]**.  
Current **alpha** version is 7.5a1.2.  
So, for **product** version, we will write 7.5.1.2 into `torbrowser_version` subsection in `rbm.conf`.  
  
### Change update channel  
We write `product` instead of `alpha` into `torbrowser_update_channel` in `projects/firefox/config`.  
```
  torbrowser_update_channel: product
```
  
### Add a new `build_target`  
`build_target` is defined in `projects/release/config`.  
By default, **alpha**, **release**, **nightly** and **testbuild** are defined.  
We now define **product** build_target by adding the following lines in `targets` section.  
```
  product:
    output_dir: 'product/unsigned'
    var:
      build_target: release
``` 
This will add **product** build_target based on **release** build and the final packages will be stored in `product/unsigned/#version` directory.  
  
### Add additional `Make` parameters for **product** build.  
Now we add **product** build parameters to by adding the following lines in `Makefile`.  
```
product: submodule-update
	$(rbm) build release --target product --target torbrowser-all

product-linux-x86_64: submodule-update
	$(rbm) build release --target product --target torbrowser-linux-x86_64

product-linux-i686: submodule-update
	$(rbm) build release --target product --target torbrowser-linux-i686

product-windows-i686: submodule-update
	$(rbm) build release --target product --target torbrowser-windows-i686

product-osx-x86_64: submodule-update
	$(rbm) build release --target product --target torbrowser-osx-x86_64
```
Now we can use the following commands to build `product` packages.  
```
make product
```
or  
```
make product-linux-x86_64
```
 
## Update server
Login to update server and make changes to `/var/www/torupdates/config.yml`.  
Add the following line to `channels` section.  
```
    product: 7.5.1.2
```
This indicates that the last `product` build is 7.5.1.2.
Go to `versions` section and add/edit the following lines.  
(If this is the first time to create `product` channel then the following lines should be added right after `alpha` channel subsection.)  
```
    7.5.1.2:
        platformVersion: 52.2.0
        detailsURL: https://jondobrowser.jondos.de/blog/jondobrowser-released/product/
        incremental_from:
          - 7.0
        migrate_archs:
          osx32: osx64
```
Now we run the following command to update the server response.  
```
./update_responses
```

## Update version check response
There are 2 version checking mechanisms in JonDoBrowser.  
First, browser itself checks for updates regularly and this has already been handled by the above steps. (`jondobrowser-torupdates`)  
Seconds, Jondobutton and Torbutton pulls the latest version list from server and check whether the current version is included in that list.  
This list is stored in `/var/www/torupdates/htdocs/blog/RecommendedVersions` on update server.  
Currently this list is maintained manually.  
Add the following line in `RecommendedVersions`.  
```
"7.5.1.2",
```

## Last step : Update changelog
When JonDoBrowser prompts user to do update, there is a link that points to details about that update.  
This points to `https://jondobrowser.jondos.de/blog/jondobrowser-released/product/`.  
Edit `/var/www/torupdates/htdocs/blog/jondobrowser-released/product/index.html`.  