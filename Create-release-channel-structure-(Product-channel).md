This project combined with `jondobrowser-torupdates` project can be used to create a new release channel.  
In this wiki page, we are going to create **product** channel.  
When we develop JonDoBrowser, we mainly work on **alpha** channel.  
Hence, the default channel is **alpha** channel.  
When a new release is ready, we push this changes to **product** channel and make announcement.  
  
### Update version information
JonDoBrowser **alpha** versioning conventions are **[Torbrowser major version number].[Torbrowser minor version number][Torbrowser build type][Torbrowser build number1].[Torbrowser build number2].[JonDoBrowser Update number]**.  
E.g., JonDoBrowser 7.5a5.5.1 is first alpha version based on Torbrowser 7.5a5-build5.  
JonDoBrowser **product** versioning conventions are **[Torbrowser major version number].[Torbrowser minor version number].[Torbrowser build number1].[Torbrowser build number2][JonDoBrowser Update number]**.  
Current **alpha** version is 7.5a5.5.54.  
For **product** version based on 7.5a5.5.54, we will write 7.5.5.54 into `torbrowser_version` subsection in `rbm.conf`.  
   
### Add a new `build_target`  
(If you have already added product build_target, you can skip this step.)  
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
(If you have already added product build_target, you can skip this step.)  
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
    product: 7.5.5.54
```
This indicates that the last `product` build is 7.5.5.54.
Go to `versions` section and add/edit the following lines.  
(If this is the first time to create `product` channel then the following lines should be added right after `alpha` channel subsection.)  
```
    7.5.5.54:
        platformVersion: 52.4.0
        detailsURL: https://jondobrowser.jondos.de/blog/jondobrowser-released/product/
        incremental_from:
          - 7.5.5.51
        migrate_archs:
          osx32: osx64
```
Now we run the following command to update the server response.  
```
./gen_incrementals
./update_responses
```

## Update version check response
There are 2 version checking mechanisms in JonDoBrowser.  
First, browser itself checks for updates regularly and this has already been handled by the above steps. (`jondobrowser-torupdates`)  
Second, Jondobutton and Torbutton pulls the latest version list from server and check whether the current version is included in that list.  
This list is stored in `/var/www/torupdates/htdocs/blog/RecommendedVersions` on update server.  
Currently this list is maintained manually.  
Add(or replace the previous product version line with) the following line in `RecommendedVersions`.  
```
"7.5.5.54",
```

## Last step : Update changelog
When JonDoBrowser prompts user to do update, there is a link that points to details about that update.  
This points to `https://jondobrowser.jondos.de/blog/jondobrowser-released/product/`.  
Edit `/var/www/torupdates/htdocs/blog/jondobrowser-released/product/index.html`.  