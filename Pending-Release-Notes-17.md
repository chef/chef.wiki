## Compliance Phase Improvements

## New Resources

## Resource Updates
* Updated Chef to properly understand Windows 11 versions ([#13743](https://github.com/chef/chef/pull/13743))
* Removed support for Debian 9 ([#13738](https://github.com/chef/chef/pull/13738))
* Numerous Updates to properly support Ruby 3.0 while still supporting Ruby 2.7
* Windows User Privilege - Backport changes from v18 to v17 for documentation and missing privilege in verify list ([#13254](https://github.com/chef/chef/pull/13254))
* Backporting a fix for the Linux testers that fixes a resolver_conf issue [#13257](https://github.com/chef/chef/pull/13257)
* Stop executing locale-gen on every chef run [#12905](https://github.com/chef/chef/pull/12905)
* Fix error "error validating X-Vault-AWS-IAM-Server-ID header: missing header X-Vault-AWS-IAM-Server-ID" in Hashi Vault secret manager for AWS IAM auth method  [#12957](https://github.com/chef/chef/pull/12957)
* Add rubygems_url property to chef_client_config resource [#12978](https://github.com/chef/chef/pull/12978)
* Use dist constant when invoking knife configure [#12927](https://github.com/chef/chef/pull/12927)
* Flush package cache after registering or unregistering with rhsm_register [#12909](https://github.com/chef/chef/pull/12909)
* Backport Windows Certificate fixes to Chef-17 [#12912](https://github.com/chef/chef/pull/12912)
* Handling compliance phase error [#12872](https://github.com/chef/chef/pull/12872)
* chef_client_config template rendering [#12826](https://github.com/chef/chef/pull/12826)
* Fix pem generation when user created [#12772](https://github.com/chef/chef/pull/12772)
* Fix attribute performance issues in node.read (Chef-17) [#12743](https://github.com/chef/chef/pull/12743)

## Packaging
* Removed i386 support ([#13694](https://github.com/chef/chef/pull/13694))
* Updates to the build process to account for Habitat not being installed correctly [#13266](https://github.com/chef/chef/pull/13266)

## Security
* Bump dependencies for net-ssh 7.x for RHEL 9 and Ubuntu 22.04 ssh [#13332](https://github.com/chef/chef/pull/13332)
* Chef-Vault updated to version 4.1.11 [#13583](https://github.com/chef/chef/pull/13583)
* Backport - Set and Manage the Secret vault used to store secrets with [#12856](https://github.com/chef/chef/pull/12856)
