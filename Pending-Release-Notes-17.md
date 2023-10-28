## Backports

This release backports several features and fixes from Chef Infra Client 18.

### Resource Updates

This release backports the following resource updates from Chef Infra Client 18:

- Add the `rubygems_url` property to the chef_client_config resource. [#12978](https://github.com/chef/chef/pull/12978)
- Update the rhsm_register resource so that it flushes the internal package cache after registering with Red Hat Satellite. [#12909](https://github.com/chef/chef/pull/12909)
- Update Chocolatey resource to support version 2.x. [#13928](https://github.com/chef/chef/pull/13928)

### Security

This release backports the following security updates from Chef Infra Client 18:

- Add the ability to set a default secret service and secret service configuration. [#12856](https://github.com/chef/chef/pull/12856)
- Fixed an issue where properties with `desired_state: false` and `sensitive: true` would report data to the resource reporter. [#13014](https://github.com/chef/chef/pull/13014)
- Update to openssl per CVE-2022-2068. [#13911](https://github.com/chef/chef/pull/13911)
- Backporting a fix for sensitive properties displaying for Linux. [#13817](https://github.com/chef/chef/pull/13817)
- Added support for verifying FIPS support for Windows [#13975](https://github.com/chef/chef/pull/13975)
- Update Openssl support to 1.0.2zi to overcome CVE's [#14046](https://github.com/chef/chef/pull/14046)

### Bug fixes

This release backports the following bug fixes from Chef Infra Client 18:

- Fix an issue on Windows where storing client keys in the Windows certificate store did not fully support more than one user. [#13552](https://github.com/chef/chef/pull/13552)
- Fix an issue where a PEM file is not generated when a new user created. [#12772](https://github.com/chef/chef/pull/12772)
- Fix a performance issue when reading attributes from nodes. [#12743](https://github.com/chef/chef/pull/12743)
- Fix the rendering of `ohai_disabled_plugins` and `ohai_optional_plugins` properties in the client.rb template. [#12826](https://github.com/chef/chef/pull/12826)
- Fix missing X-Vault-AWS-IAM-Server-ID header in the Secrets Management Integration helper when using AWS IAM to fetch secrets from HashiCorp Vault. [#12957](https://github.com/chef/chef/pull/12957)
- Fix the locale resource regenerated all installed locales on every Chef Infra run. [#12905](https://github.com/chef/chef/pull/12905)
- Fix bug where ChefSpec fails to load Compliance Profiles in Compliance Phase that contain an InSpec profile. (#12830)
- Updated the Resolv gem so it loads properly on Windows [#13771](https://github.com/chef/chef/pull/13771)
- Updated EOL support to allow users to override the date [#13753](https://github.com/chef/chef/pull/13753)
- Fix a bug related to Compliance Phase returning NoMethodError [#12872](https://github.com/chef/chef/pull/12872)
- Backport: (macos_userdefaults) fix for user attr bug [#12825](https://github.com/chef/chef/pull/12825)
- Backport: Prevent locale-gen from executing every chef run [#12905](https://github.com/chef/chef/pull/12905)

## Packaging

- Remove support for Debian 9. ([#13738](https://github.com/chef/chef/pull/13738))
- Remove support for i386 platforms. ([#13694](https://github.com/chef/chef/pull/13694))
- Remove support for Freebsd 11. ([#12870](https://github.com/chef/chef/pull/12870))
- Add support for Rocky Linux 8, and 9. ([#14048](https://github.com/chef/chef/pull/14048))

## Dependencies

- Bump dependencies for net-ssh 7.x for RHEL 9 and Ubuntu 22.04 [#13332](https://github.com/chef/chef/pull/13332)
- Bump chef-vault to 4.1.11 [#13583](https://github.com/chef/chef/pull/13583)

