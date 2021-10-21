## Compliance Phase Improvements

## Secrets Manager Integration

Our beta secrets manager helper now supports for multiple User Assigned Managed Identities in Azure. Thanks for this improvement [@jasonwbarnett](https://github.com/jasonwbarnett)!

* https://github.com/chef/chef/pull/12139

## Target Mode

Our Target Mode beta for executing Chef Infra on remote systems without the client installed has multiple improvements. Thanks [@tecracer-theinen](https://github.com/tecracer-theinen)!

* https://github.com/chef/ohai/pull/1698
* https://github.com/chef/chef/pull/12151

## New Resources

## Resource Updates

### subversion

https://github.com/chef/chef/pull/12150

### chocolatey_source

https://github.com/chef/chef/pull/12159

### macos_userdefaults

https://github.com/chef/chef/pull/11898

## Bug Fixes

* Fix failing knife gem installs on Windows.
* Fix detection of 32bit Windows applications on 64bit Windows installations in `node['packages']`
* Ruby deprecation warnings in Ohai on Windows and macOS hosts have been resolved.

## Packaging

## Security