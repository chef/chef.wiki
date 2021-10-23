## Compliance Phase Improvements

## Secrets Manager Integration

### Improved Azure Key Vault Support

Our beta secrets manager helper now includes support using Azure Key Vault on VMs which have multiple User Assigned Managed Identities. New `client_id`, `object_id`, and `mi_res_id` options have been introduced to allow specifying the correct identity. When these options are omitted the system-assigned identity is used, as previous releases of the helper behaved. See the [Azure docs](https://docs.microsoft.com/en-us/azure/app-service/overview-managed-identity?tabs=dotnet#using-the-rest-protocol) for more information.


**Fetching Secret Using Specified `client_id`**

```ruby
secret(name: "test3", service: :azure_key_vault, config: { client_id: "3fc5c05e-604c-44ef-b27b-36da9d78c470" })
```

**Fetching Secret Using Specified `object_id`**

```ruby
secret(name: "test3", service: :azure_key_vault, config: { object_id: "3fc5c05e-604c-44ef-b27b-36da9d78c470" })
```

**Fetching Secret Using Specified `mi_res_id`**

```ruby
secret(name: "test3", service: :azure_key_vault, config: { mi_res_id: "3fc5c05e-604c-44ef-b27b-36da9d78c470" })
```

Thanks for this improvement [@jasonwbarnett](https://github.com/jasonwbarnett)!

## Target Mode

Our Target Mode beta for executing Chef Infra on remote systems without the client installed has multiple improvements. Thanks [@tecracer-theinen](https://github.com/tecracer-theinen)!

* https://github.com/chef/ohai/pull/1698
* https://github.com/chef/chef/pull/12151

## Resource Updates

### chocolatey_source

The `chocolatey_source` resource now supports setting up authenticated sources. See the [chocolatey_source resource documentation](https://docs.chef.io/resources/chocolatey_source/) for more information on the new properties introduced to support user/password or certificate authentication. Thanks for this improvement [@gep13](https://github.com/gep13)!

### cron

The `cron` resource no longer fails if the cron entry has been commented out in the crontab file. Thanks for this fix [@wheatevo](https://github.com/wheatevo)!

### kernel_module

The `kernel_module` resource now includes an `:enable` action to allow a kernel module to be installed if it was previously disabled. Thanks for this improvement [@qubitrenegade](https://github.com/qubitrenegade)!

### macos_userdefaults

The `macos_userdefaults` resource has been rewritten from the ground up to use native macOS API calls instead of shelling out to command line tools. This rewrite improves reliability when setting complex data types in the resource.

### subversion

Failures running the `subversion` resource have been resolved. Thanks for this fix [@tomhughes](https://github.com/tomhughes)!

## Bug Fixes

* Fix failing knife gem installs on Windows.
* Fix detection of 32bit Windows applications on 64bit Windows installations in `node['packages']`
* Ruby deprecation warnings in Ohai on Windows and macOS hosts have been resolved.