Let's take `jondobrowser-torbutton` as an example.  
Its `master` branch is used for the original `torbutton`'s development.  
When a new release of `torbutton` becomes available, we pull the change from [`upstream master`]  (https://gitweb.torproject.org/torbutton.git/) and merge it to `master`.  
We don't want any conflict between the original `torbutton` and our modified `jondobrowser-torbutton`.  
So we don't work on `master` branch, we rather work on a new branch for every release of `torbutton`.  
Currently torbutton is 1.9.7.4.  
Let's suppose we want to upgrade to a new version 1.9.7.5.  
## 1. Creating a development branch  
First, we will need to pull the latest changes from [torbutton](https://gitweb.torproject.org/torbutton.git/) and merge it into our master branch.  
Then we make a new branch out of 1.9.7.5 release.  
```bash
git branch -b 1.9.7.5-branch 1.9.7.5
```
Now we apply our patch and commit the change in 1.9.7.5-branch.  
For patching, please refer to this [wiki page](https://github.com/jondos/jondobrowser-torbutton/wiki/Patching-v1.9.7.4#2-patching).  
## 2. Tagging a commit.  
In order for our new changes to be used in JonDoBrowser build, we need to tag our last commit with a **specific tagname**.  
First, get the last commit hash with  
`git log -1`  
and copy the commit hash for later use.  
Let's suppose it's 1e8fbf656b9213e0bfd77949e1677577c71d3edb.  
Next, tag the last commit with  
`git tag -a 1.9.7.5jondo1 1e8fbf656b9213e0bfd77949e1677577c71d3edb`  
If the tag already exist, we will need to provide `-f` to force overwrite it.  
`git tag -a 1.9.7.5jondo1 1e8fbf656b9213e0bfd77949e1677577c71d3edb -f`  
Note that we added `jondo` suffix to the version number. This is to differentiate this tag with the original `torbutton`'s tag.  
Please stick to this tagnaming convention, otherwise it won't be recognized by JonDoBrowser build.  
## 3. Signing a tag.  
### Get your key hash ready.  
Now we sign our tag with our private key.  
You can find available keys in your PC with  
`gpg --list-keys`  
If you don't have any keys yet, you can generate one with  
`gpg --gen-key`  
Your keys will be listed in the following way.  
```
/home/username/.gnupg/pubring.gpg
-------------------------------
pub   2048R/E3FFAD80 2017-07-18
uid                  Real Name <youremail@yourdomain>
sub   2048R/D66EE841 2017-07-18
```
We need public key hash, in this case it's `E3FFAD80`.  
### Sign your tag with your key  
We can set local git repository to use a specific key with  
`git config --local user.signingkey E3FFAD80`  
After setting local sigining key, you can use this key to sign your tag.  
`git tag -s 1.9.7.5jondo1 -m "updated some stuff" -f`  
`-f` is only needed if the tag is already signed.  
Now you can verify it's signature with  
`git tag -v 1.9.7.5jondo1`  
## 4. Tagging and Signing at the same time  
You can put a tag to a commit and sign it at the same time.  
`git tag -s 1.9.7.5jondo1` -m "updated some stuff" -f`  
This will put a tag 1.9.7.5jondo1 to the last commit and sign it at the same time.  
`-f` is used when this tag already exists.  
## 5. Push to remote
You can push your changes to remote by  
`git push`  
You can also push your tags to remote by  
`git push --tags`  
If the remote already has a tag 1.9.7.51jondo1, this will fail.  
You will need to delete the remote tag first, and resubmit it.  
`git push --delete origin 1.9.7.5jondo1`  
`git push --tags`  
Or you can push the tags forcefully.  
`git push --tags -f`  
This will force update the remote tags.  
  
That's it.
Now your changes can be used in JonDoBrowser build.
Last but not the least, please check the version number that is included in JonDoBrowser build.
It can be found in `tor-browser-build`'s [`projects/torbutton/config`](https://gitweb.torproject.org/builders/tor-browser-build.git/tree/projects/torbutton/config).  
Make sure it matches the version you just worked on.  
And don't forget to update it in `jondobrowser-build`'s `projects/torbutton/config` as well.  