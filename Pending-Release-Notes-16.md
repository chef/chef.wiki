## Bug fixes
   * Stop executing locale-gen on every chef run ([#12904](https://github.com/chef/chef/pull/12904)) Thanks [@hrak](https://github.com/hrak)
   * Fixed issue where checksum validation fails when creating/updating files because the two checksums are in different letter cases. The existing checksum validation logic was using case sensitive equality checks.([#13322](https://github.com/chef/chef/pull/13322)) Thanks [@decoyjoe](https://github.com/decoyjoe)
   * Fixed issue in `rhsm_register` resource where it does not flush chef internal package cache after registering.([#12829](https://github.com/chef/chef/issues/12829)) Thanks [@jasonwbarnett](https://github.com/jasonwbarnett)
   * Fixed indentation of condition for disabling repos.([#13529](https://github.com/chef/chef/pull/13529))

## Packaging

## Security

## Platform Support Updates
   ### 32-bit Windows 
   Chef Infra Client packages are no longer produced for 32-bit versions of Windows.

## Compliance Phase Improvements

## New Resources

## Resource Updates


