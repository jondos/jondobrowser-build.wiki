# Directory structure  
## 1. `projects` directory  
JonDoBrowser contains a number of other components, for example, JonDo, Tor, https-everywhere, etc.  
In order to successfully build JonDoBrowser, RBM (Reproducible Build Manager) is used to build each component one by one and pack them up in one package.  
* `projects` directory contains all the necessary configuration for JonDoBrowser projects and its component projects.  
There are dozens of directories in it.  
Each directory corresponds to 1 specific project that JonDoBrowser depends on.  
Each directory contains at least `config` and `build`.
* `config` file often contains project's name, version, repository URL, which commit/tag to use, which key to use for source verification, dependency list.  
* `build` file is used to build/pack the project so that it can be used inside a container.  
### `projects/tor-browser`  
This is the main project.  
#### `projects/tor-browser/config`  
`input_files` shows the dependency list of JonDoBrowser. It has firefox, JonDo, jondobutton, torbutton, tor-launcher, etc.  
Here, each `project` means that the directory with that name in `projects` directory should be used.  
Each `filename` means there is a file/directory with that name in this project directory, and there is no need to build it, just copying and pasting is enough.  
You can see the difference between `jondobrowser-build` and `tor-browser-build` by comparing these files.  
[`config in jondobrowser-build`](https://github.com/jondos/jondobrowser-build/blob/jondobrowser-7.5/projects/tor-browser/config)  
[`config in tor-browser-build`](https://gitweb.torproject.org/builders/tor-browser-build.git/tree/projects/tor-browser/config)  
#### `projects/tor-browser/build`  
This is the main script that builds JonDoBrowser.  
After all dependent projects are successfully compiled, this script is called to pack them up and make installer bundles with different language packs.  
This file has some significant differences compared to its counter-part in tor-browser-build.  
[`build in jondobrowser-build`](https://github.com/jondos/jondobrowser-build/blob/jondobrowser-7.5/projects/tor-browser/build)  
[`build in tor-browser-build`](https://gitweb.torproject.org/builders/tor-browser-build.git/tree/projects/tor-browser/build)  
### `projects/torbutton`  
This is another example of simple component in JonDoBrowser.  
#### `projects/torbutton/config`
* `git_url` is the project's repository location. It currently points to [`jondobrowser-torbutton`](https://github.com/jondos/jondobrowser-torbutton/), which is a modified version of torbutton.  
* `version` indicates torbutton version that will be included in the JonDoBrowser distribution files. Currently it is 1.9.7.4jondo2.  
* `git_hash` indicates which commit/tag to checkout in project's repository when building torbutton.  
There can be numerous branches, commits, tags and releases in a given repository.  
Some commit can lead to successful build, but some cannot.  
There maybe some unsuccessful, experimental commits after the last successful one.  
RBM is **NOT CONFIGURED to use the last commit**, rather it is configured to use specific commit/tag among those numerous commits/tags.  
This is `git_hash` field in `config` file.  
Currently it is `1.9.7.4jondo2`.  
So when you develop torbutton/jondobutton, **one thing to keep in mind** is that you should give your commit this tagname `1.9.7.4jondo2` for it to be used in JonDoBrowser build.  
For example, if `git_hash` field is `2.3.4.5jondo2`, your last successful commit should have the same tagname.  
Then it will be automatically used by JonDoBrowser build. Otherwise, it won't be used.  
For more information on tagging, please refer to [this wiki page](https://github.com/jondos/jondobrowser-build/wiki/How-to-tag-and-sign-a-commit).  
* `gpg_keyring` is the public keyring file that is used to verify the origin of the source code.  
You don't want any malicious code to be included in your final build.  
This is how you prevent it.  
When you edit some code in your repository, you commit it and put a tagname.  
Then you sign it with your own private key.  
When someone checks out this tag, they can verify that the changes are coming from you by verifying its public key with yours.  
Currently it is kaitian.gpg.  
So when you develop torbutton/jondobutton, **another thing to keep in mind** is that you should sign your tag with your private key.  
If you don't do this, JonDoBrowser build will exit with signature verification error.  
For more information on signing, please refer to [this wiki page](https://github.com/jondos/jondobrowser-build/wiki/How-to-tag-and-sign-a-commit).  
### `projects/jondobutton`  
Same as `projects/torbutton`.  
Their only difference is their project name, repository location and source codes.  
It uses [`jondobrowser-jondobutton`](https://github.com/jondos/jondobrowser-jondobutton), which is a modified version of torbutton.  
### `projects/firefox`  
Please note that this project uses [`jondobrowser-torbrowser`](https://github.com/jondos/jondobrowser-torbrowser), which is a modified version of torbrowser.  
Currently it uses tagname `jondobrowser-52.2.0esr-7.5-1-build2`.  
Its keyring is also kaitian.gpg.  
### `projects/tbb-windows-installer`
This project uses [`jondobrowser-tbb-windows-installer`](https://github.com/jondos/jondobrowser-tbb-windows-installer), which is used to make JonDoBrowser Windows Installers.  
  
## 2. `keyring` directory  
Keyring files are contained in this directory.  
These files contains torbrowser developers' public keys.  
These keys are used to verify the origin of torbrowsersource code.  
There is kaitian.gpg, which is used to check the origin of jondobrowser, jondobutton, torbutton, tbb-windows-installer source code.
  
## 3. `rbm.conf` file
This file contains JonDoBrowser version. Currently it is 7.5a1.1.  
If you want to add/delete a language pack, you can do so by including/removing an item in `locales` section in this file.  
Currently it only contains `de`.  
`en-US` is the default.  
So this will build 2 versions, 1 for English and 1 for German.

