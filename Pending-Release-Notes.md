## Bug Fixes

- Resolved a failure in `windows_feature_powershell` introduced in Chef Infra Client 17.8

## Secrets Manager Integrations

### HashiCorp Vault AppRole Support

The `secrets` helper now supports fetching secrets from HashiCorp Vault using AppRole Authentication.

Fetching secret data using an AppRole ID and an associated AppRole Secret ID:

```ruby
secret(name: 'secret/example',
      service: :hashi_vault,
      config: {
        vault_addr: 'vault.example.com',
        auth_method: :approle,
        approle_id: "11111111-abcd-1111-abcd-111111111111",
        approle_secret_id: "22222222-abcd-2222-abcd-222222222222"
      })
```

Fetching secret data using a token and an AppRole name creates a Secret ID associated to with that AppRole:

```ruby
secret(name: 'secret/example',
      service: :hashi_vault,
      config: {
        vault_addr: 'vault.example.com',
        auth_method: :approle,
        approle_name: "my-approle",
        token: '123456'
      })
```

## Resource Updates

### homebrew_tap

The `homebrew_tap` resource has been updated to remove the `full` property. Homebrew no longer supports the `--full` option, and attempting to use it causes homebrew to fail.

### yum_package

The `yum_package` has received extensive refactoring to align functionality with `dnf_package` and expand the ways in which package names and versions can be provided.

The following ways of calling `yum_package` with a single name argument have been fixed and are now supported:

```ruby
yum_package "ypbind-3:1.37.1"
yum_package "ypbind-3:1.37.1-9.el7"
```

The following ways of calling `yum_package` with a single name argument are still supported:

```ruby
yum_package "ypbind-1.37.1"
yum_package "ypbind-1.37*"
yum_package "ypbind-1.37.1-*"
yum_package "ypbind-1.37*-*"
yum_package "ypbind-*:1.37.1-*"
yum_package "ypbind-*:1.37*-*"
yum_package "ypbind-1.37.1-9.el7"
yum_package "ypbind-1.37*-9.el7"
yum_package "ypbind-1.37.1-9.*"
```

The following ways of calling `yum_package` with a single named argument do not properly match candidate versions (due to support in the underlying yum libraries) and will fail:

```ruby
yum_package "ypbind-3:1.37*-9.el7"
yum_package "ypbind-3:1.37.*"
yum_package "ypbind-3:1.37.1-9.*"
```

The following ways of calling `yum_package` with a version property have been fixed and are now supported:

```ruby
yum_package "ypbind" do
  version "1.37*"
end
yum_package "ypbind" do
  version "1.37.1-*"
end
yum_package "ypbind" do
  version "1.37*-*"
end
yum_package "ypbind" do
  version "3:1.37.1-9.el7"
end
yum_package "ypbind" do
  version "*:1.37.1-*"
end
yum_package "ypbind" do
  version "*:1.37*-*"
end
yum_package "ypbind" do
  version "1.37.1-9.el7"
end
yum_package "ypbind" do
  version "1.37*-9.el7"
end
yum_package "ypbind" do
  version "1.37.1-9.*"
end
```

The following ways of calling` yum_package` with a version property were not idempotent and that has been fixed (there was previously no way to correctly use the version property of the `yum_package` resource and have it behave idempotently):

```ruby
yum_package "ypbind" do
  version "1.37.1"
end

yum_package "ypbind" do
  version "3:1.37.1"
end
```

The following ways of calling `yum_package` with a version property do not properly match candidate versions (due to support in the underlying yum libraries) and will fail:

```ruby
yum_package "ypbind" do
  version "3:1.37*-9.el7"
end
yum_package "ypbind" do
  version "3:1.37.*"
end
yum_package "ypbind" do
  version "3:1.37.1-9.*"
end
```

Users are highly encouraged to always provide the full EVR (epoch-version-release) of an RPM as the chef version since omitting the epoch is ambiguous and rpm/yum/dnf libraries tend to assume zero when omitted. Even though the version with the epoch and release omitted is accepted by the underlying yum libraries (`1.37.1`), it is highly recommended to never rely on being able to omit the epoch. Omitting the release is also not a best practice, but may be required due to the convention of embedding the distro string in the release.

The same fixes apply to the `:upgrade` action.  The `:remove` action may have been similarly fixed and many additional tests have been added to the test suite around idempotency and correctness.

## System Detection

### Improved VMware detection

Ohai now collects hypervisor information on Windows guests and provides more information in the `node['vmware']` attribute.
The properties `node['vmware']['host']` and `node['vmware']['guest']` provide more information about the hypervisor and the running version of the VMware Tools package. For example, you can use `node['vmware'] to get information about VM running on VMware vSphere:

```json
{
  "host": {
    "type": "vmware_vsphere",
    "version": "VMware ESX 7.0.0 build-15843807"
  },
  "guest": {
    "vmware_tools_version": "11.0.5.17716"
  },
  "hosttime": "09 Dec 2021 12:16:55",
  "speed": "1992 MHz",
  "sessionid": "0x5ff24c6ec541d5ac",
  "balloon": "0 MB",
  "swap": "0 MB",
  "memlimit": "4294967295 MB",
  "memres": "0 MB",
  "cpures": "0 MHz",
  "cpulimit": "4294967295 MHz",
  "upgrade": "",
  "timesync": "Disabled"
}
```

The Chef Infra language also has two new helpers for detecting the guest VMware hypervisor:

* `vmware_desktop?`: Determine if the current node is virtualized on VMware Desktop (Fusion/Player/Workstation).
* `vmware_vsphere?`: Determine if the current node is virtualized on VMware vSphere (ESX).

Thanks for this new functionality [@tecracer-theinen](https://github.com/tecracer-theinen)!

## Packaging

### RHEL 8 Build ID

Chef Infra Client packages no longer install a build ID file that prevents installing other Chef packages such as Infra Server or Workstation.

