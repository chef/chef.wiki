## Compliance Phase Improvements

## New Resources

## Resource Updates

#### Userdefaults

The `user` property was not being used when `host` wasn't passed. This is because of how the native corefoundation APIs work where we can either pass both to `CFPreferencesSetValue` or pass none to `CFPreferencesSetAppValue`. This update sets default values for user and host as current user and any host.

#### Selinux_user and Selinux_login

Existing resources in the Chef client do not allow managing SELinux users or SELinux user to OS login mappings. The new `selinux_user` and `selinux_login` resources enable this functionality.

#### Launchd

Update to the MacOS Launchd resource for the `associated_bundle_identifiers` property to accept an array instead of just a hash of values

#### Apt_repository Expiration Keys refactor

Fix handling of GPG keys that have expiration date extensions

#### Bash Double Escape Example

Using escape characters to preserve strings can be tricky. This update shows how to double-escape a backslash to preserve it in text.




## Packaging

#### Chef-Foundation

We updated Chef-Foundation, a common set of tools for building chef with, to use the updated proxy engine - proxifier2. This allowed us to get rid of some custom code and reduce our overhead

#### Chef-Dictionary

We updated our cspell to pull down the chef-dictionary to make linting work more efficient

#### Omnibus

The error-handling in Omnibus was updated to correct for some silent failures that might impact customer tooling and builds

#### Chocolatey

Internal tooling around how we release Choco was updated

#### Debugging Habitat

A document on how to effectively debug the Effortless pattern was added to the docs site on Github. This is helpful for customers in their own environments

#### Amazon / EC2 Update

Running Chef and fetching a cookbook bundle from S3 via `--recipe-url` crashed if EC2 instance profiles were used instead of local configuration. This is now corrected

#### Containerization

We moved all our build and test processes over to use containers to make it easier to get insights into things sooner.

#### Zypper Update

We were having issues with Zypper repositories randomly disappearing and making builds and testing unstable. We added our own repository which customers can take advantage of in their own testing.

## Security

#### Test Certificates

As part of ongoing work, we updated new Digicert-based certificates for testing with. These need to be updated sporadically and we're updating you here in case this impacts your own testing

#### Windows Certificates

We introduced a feature for Windows admins to allow them to store the chef-client private key in the Certificate Store. However, it did not allow for the scenario where 2 or more users shared a node, or for the common pattern of having an admin deploy a node and then have that node managed by the System account. This update corrects that.
