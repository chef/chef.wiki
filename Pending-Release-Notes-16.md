## Bug Fixes

- Removed ERROR logs when retrying failed communication with the Chef Infra Server.

## Resource Updates

### archive_file

The `archive_file` resource has been improved by upgrading the `libarchive` library it uses, which includes the following improvements:
  - Support for PWB and v7 binary CPIO formats.
  - Support for the deflate algorithm in symbolic link decompression with zip files.
  - Various bug fixes when working with CAB, ZIP, 7zip, and RAR files.

### mount

The `mount` resource no longer strips trailing `/` values when the mount point is just `/`. Thanks for this fix [@jiokmiso](https://github.com/jiokmiso)!

### ulimit

The `ulimit` resource now supports setting `sensitive true` to prevent logging ulimit data as it is written to disk.

### windows_uac

The `windows_uac` resource now sets the proper registry key value when using the `consent_behavior_users` property. Thanks for reporting this [@ahembree](https://github.com/ahembree)!

### windows_user_privilege

The `windows_user_privilege` resource no longer fails with an error stating that the `privilege` property needs to be set, even if it is set.

## Security

### OpenSSL 1.0.2za

OpenSSL has been updated from 1.0.2y to 1.0.2za on non-macOS systems to resolve [CVE-2021-3712](https://nvd.nist.gov/vuln/detail/CVE-2021-3712).

#### OpenSSL 1.1.1l

OpenSSL has been updated from 1.1.1k to 1.1.1l on macOS systems to resolve the following CVEs:

- [CVE-2021-3711](https://nvd.nist.gov/vuln/detail/CVE-2021-3711)
- [CVE-2021-3712](https://nvd.nist.gov/vuln/detail/CVE-2021-3712)

#### libarchive 3.5.2

Updated the libarchive library that powers the `archive_file` resource from 3.5.1 to 3.5.2 to resolve security vulnerabilities in libarchive's handling of symbolic links.


## Package Improvements

### Intel macOS Monterey Packages

Chef Infra Client packages are now produced for Apple's macOS Monterey preview release on Intel architecture in addition to M1 architecture.



TODO

chef-vault 4.1.0 -> 4.1.4

inspec-core (4.38.9) -> inspec-core (4.41.20)

Deprecations


    class PolicyfileCompatMode < Base
      target 35
    end

    class AttributeWhitelistConfiguration < Base
      target 34
    end
