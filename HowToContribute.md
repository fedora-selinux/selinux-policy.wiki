##Contributing
If you are interested in Fedora SELinux policy development, feel free to contact us on the 
* [Fedora SELinux Policy GitHub](https://github.com/fedora-selinux/selinux-policy.git)

For more detail questions, ideas and bugs, you can use 

* [Fedora SELinux mailing list](https://lists.fedoraproject.org/pipermail/selinux/)
* [Red Hat Bugzilla](https://bugzilla.redhat.com)
* _#fedora-selinux_ on _irc.freenode.net_

or upstream channels

* [Reference Policy GitHub](https://github.com/TresysTechnology/refpolicy)
* [Reference Policy mailing list](http://oss.tresys.com/mailman/listinfo/refpolicy)
* _#selinux_ on _irc.freenode.net_

Fedora SELinux policy changes should be submitted by pull requests on GitHub.

##Patches
When submitting patches against Fedora Policy Github, try to follow these advices:
* Make sure you create a new pull request against up-to-date repositories.
* Do not increase the version numbers in the policy_module() lines.
* Make logical and small changes per a commit.
 * More commits can be a part of one pull request.
* If possible, try to avoid disjoint changes to different modules in a single commit.
* Proposed changes should not break anything.
* Proposed changes should be
 * tested
 * commented
 * compilable 

For more details, where/how you could create/test your fixes, see [Packaging section](https://github.com/fedora-selinux/selinux-policy/wiki/Packaging) on thiw wiki.



