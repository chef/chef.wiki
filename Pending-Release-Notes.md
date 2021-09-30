## Compliance Phase Improvements

### InSpec 4.46.13

InSpec has been updated from 4.41.20 to 4.46.13 with the following enhancements:

- Added `rocky` and `almalinux` Linux distributions to `service` resource.
- Added the ability to handle files without headers in the `csv` resource.
- Added the option to establish connection using a UNIX socket in the `postgres_session` resource.
- Fixed the `opa_cli` and `opa_api` resources so they are able to verify an empty result.

## Resource Updates

### powershell_package_source

The `powershell_package_source` was updated to support authenticating to package sources with a username and password. The existing `url` property has also been renamed to `source_location`, which better describes the purpose of this property. The existing `url` property will continue to function for backwards compatibility with existing cookbook code.

### openssl_x509_certificate

The `openssl_x509_certificate` resource was updated to correctly use the provided CA key when signing the new certificate. Thanks for reporting this [@nico-loeber](https://github.com/nico-loeber)!

## Packaging

### Ubuntu 16.04

We are now once again producing packages for Ubuntu 16.04. Canonical has extended support for Ubuntu releases for a full 10 years so the previously EOL Ubuntu 16.04 release is no longer EOL.

## Packaging

We are now shipping packages for the following new platforms:

- Debian 11 amd64/arm64
- Windows 11
- Windows 2022
- Ubuntu 16.04 (no longer EOL with vendor)

## Security

### OpenSSL 1.0.2zb

OpenSSL has been updated from 1.0.2za to 1.0.2zb to resolve issues with Let's Encrypt certificates.

### cacerts

The cacerts bundle has been updated to the 2021-07-25 release which removes older expired root certificates and adds the following new root certificates:

* AC RAIZ FNMT-RCM SERVIDORES SEGUROS
* GlobalSign Root R46
* GlobalSign Root E46
* GLOBALTRUST 2020
* ANF Secure Server Root CA
* Certum EC-384 CA
* Certum Trusted Root CA




