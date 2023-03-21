
-----------------------------------------------------------------------------------------
## **NOTE**:&nbsp;&nbsp;This release does not have Infra Client packages for AIX systems
-----------------------------------------------------------------------------------------
 
## New Resources

### selinux_user and selinux_login resources

Added the new [selinux_user](https://docs.chef.io/resource/selinux_user) and [selinux_login](https://docs.chef.io/resource/selinux_login) resources. ([#13511](https://github.com/chef/chef/pull/13511))

The **selinux_user** resource allows you to manage the security level, security range, and roles for a given SELinux user.

The **selinux_login** resource allows you to manage the security range and associated SELinux user mapping for a given OS login.

Thanks [wheatevo](https://github.com/wheatevo)!

## Resource Updates

### macos_userdefaults resource

We fixed an issue in the [macos_userdefaults resource](https://docs.chef.io/resources/macos_userdefaults/) where the `user` property was not being used when `host` property wasn't passed. This update sets default values for `user` and `host` as the current user and any host. ([#12791](https://github.com/chef/chef/pull/12791))

### launchd resource

Updated the `associated_bundle_identifiers` property in the macOS [**launchd** resource](https://docs.chef.io/resources/launchd/) to accept an array instead of just a hash of values. Thanks [Arequ](https://github.com/Arequ)! ([#13477](https://github.com/chef/chef/pull/13477))

### apt_repository resource

Updated the [apt_repository resource](https://docs.chef.io/resources/apt_repository/) so that the apt-keys are updated if the expiration of a key is updated without changing the fingerprint. Thanks [tmccombs](https://github.com/tmccombs)! ([#13535](https://github.com/chef/chef/pull/13535)).

## Security

### Test Certificates

As part of ongoing work, we updated new Digicert-based certificates for testing. These need to be updated sporadically and we're updating you here in case this impacts your own testing. ([#13625](https://github.com/chef/chef/pull/13625))

### Windows Certificates

We introduced a feature for Windows admins to allow them to store the Chef Infra Client private key in the certificate store. However, it did not allow for the scenario where two or more users shared a node, or for the common pattern of having an admin deploy a node and then have that node managed by the System account. This update corrects that. ([#13552](https://github.com/chef/chef/pull/13552))
