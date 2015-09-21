## Purpose

SELinux Fedora Policy is a large patch off the mainline. The [fedora-selinux/selinux-policy](https://github.com/selinux-policy/selinux-policy.git) makes Fedora Policy packaging more simpler and transparent for developers, upstream developers and users. It is used for applying downstream Fedora fixes, for a communication about proposed/committed changes, for a communication with upstream and with community. It reflects upstream repository structure to make a way for submitting patches to upstream much more easier.  

## Structure

### github
On GitHub, we have two branches for each dist-git repository.

    $ git remote -v
    origin	git@github.com:selinux-policy/selinux-policy.git (fetch)

    $ git branch -r
      origin/HEAD -> origin/master
      origin/f22-base
      origin/f22-contrib
      origin/f23-base
      origin/f23-contrib
      origin/master
      origin/rawhide-base
      origin/rawhide-contrib

Note: _master_ branch on GitHub does not reflect master branch in dist-git. For this purpose, they are created _rawhide-base_/_rawhide-contrib_ github branches.

### dist-git

Package sources in dist-git are composed from release tarballs, _policy-$FEDORA_RELEASE-{contrib,base}.patch_ files files together with another configuration files.

    $ git ls-tree --name-only HEAD
    ..
    policy-f23-base.patch
    policy-f23-contrib.patch
    selinux-policy.spec
    ..

The most important are _policy-$FEDORA_RELEASE-{contrib,base}.patch_ files which are generated from dist-git branches for given release by the specific way. You can see a comment in _selinux-policy.spec_ file

    # Use the following commands to create patches from https://github.com/fedora-selinux/selinux-policy
    # git diff eb4512f6eb13792c76ff8d3e6f2df3a7155db577 f23-base > policy-f23-base.patch
    # git diff 64302b790bf2b39d93610e1452c8361d56966ae0 f23-contrib > policy-f23-contrib.patch

The given commit numbers matching Upstream Reference Policy commits against which we did an upstream merge and created release tarballs.

## Build process

1. clone [fedora-selinux/selinux-policy](https://github.com/fedora-selinux/selinux-policy) repository
	
		$ cd ~/devel/github
		$ git clone git@github.com:fedora-selinux/selinux-policy.git
		$ cd selinux-policy

1. create, backport, cherry-pick needed changes to a particular branch and push them

1. generate patches for chosen branche(s)

		$ git diff eb4512f6eb13792c76ff8d3e6f2df3a7155db577 f23-base > policy-f23-base.patch
		$ git diff 64302b790bf2b39d93610e1452c8361d56966ae0 f23-contrib > policy-f23-contrib.patch

1. clone **selinux-policy** dist-git repository

		$ cd ~/devel/dist-git
		$ fedpkg clone selinux-policy 
		$ cd selinux-policy

1. recreate *policy-$FEDORA_RELEASE-{contrib,base}.patch* files

		$ cp ~/devel/github/selinux-policy/policy-$FEDORA_RELEASE-{contrib,base}.patch ~/devel/dist-git/selinux-policy

1. add changes to the dist-git repository, bump release, create a changelog entry, commit and push
1. build the package
	
		$ fedpkg build
