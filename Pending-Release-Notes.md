## Bug Fixes

- Resolved a failure in `windows_feature_powershell` introduced in Chef Infra Client 17.8
- The `full` property has been removed from the `homebrew_tap` resource as homebrew no longer supports the `--full` option and using this property would cause homebrew to fail.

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

Fetching secret data using a token along with an AppRole name which will create a Secret ID associated to the AppRole:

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

## System Detection

### Improved VMware detection

Ohai has been improved to provide more information in the `node['vmware']` attribute. Hypervisor information will now be collected on Windows guests and new `node['vmware']['host']` and `node['vmware']['guest']` attributes provide additional information on the hypervisor and the running version of the VMware Tools package. For example on a VM running on VMware vSphere you will now receive the following information in `node['vmware']`:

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

The Chef Infra language has also been extended with two new helpers for detecting what VMware hypervisor a guest is running on:

* `vmware_desktop?`: Determine if the current node is virtualized on VMware Desktop (Fusion/Player/Workstation).
* `vmware_vsphere?`: Determine if the current node is virtualized on VMware vSphere (ESX).

Thanks for this new functionality [@tecracer-theinen](https://github.com/tecracer-theinen)!

## Packaging

### RHEL 8 Build ID

Chef Infra Client packages no longer install a build ID file that would prevent installing other Chef packages such as Infra Server or Workstation.

