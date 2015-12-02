## Overview ##

SELinux Fedora policy provides a process isolation for a huge number of components. Most of these components are not a part of Fedora systems and come from large projects like OpenStack. These projects are optional, they have different time lines and bring an additional complexity for the default distro policy. As a consequence the default security policy is larger and increase system resources. 

## Cases ##

* We start from the scratch and there are no existing policies for a possible project then we can easily ship own security policy within this project. 

 There is existing documentation how to package own policy

 http://lvrabec-selinux.rhcloud.com/2015/07/07/how-to-create-selinux-product-policy/

* Otherwise there is an existing policy in the distro policy which needs to dropped and shipped by a project. In such cases the packaging is the same as it is described in the previous article but  some difficulties come out. 

 The key issue comes from a policy language for cases where we need to access private project types from the distro policy. To don't break basic policy concepts (modularity) we need to have a way how to pass private project types in the distro policy rather than require them in project policies.

 http://lvrabec-selinux.rhcloud.com/2015/12/01/troubles-with-custom-selinux-modules/
 
## Benefits ##
 * better integrity of the default policy
 * performance 
 * shared SELinux knowledge

## Difficulties ##
 * mentioned policy language issues
 * reviews of these project policies
 * upstreamed project policies

## Future ##
 * CIL language with module priorities

 The biggest issue comes out with the fact these project policies can be a default part of the usptream policy. Distro policies are based on this upstream policy and they would need to have additional logic to sync what should and what should not be a part of distro policies.

 There could be CIL with module priorities really helpful. As it is described in [CIL - module priorities blog](https://mgrepl.wordpress.com/2015/07/31/cil-part2-module-priorities/), we could ship sources of these project policies, have them enabled/disabled and project policies could be easily install/remove them from distro policies due to module priorities. No more policy rules conflicts due to higher priority for custom modules.




