
Release Date: 12 December, 2024.

## Security

- Updated REXML to 3.4.0 to address CVE-2024-49761. ([#14823](https://github.com/chef/chef/pull/14823))

## Improvements

- Added a new `signed_by` option for `apt_repository` resource. ([#14131](https://github.com/chef/chef/pull/14131))
- Updated the `only_record_changes` option for `registry_key` resource to be `true` by default for cleaner reports. ([#14883](https://github.com/chef/chef/pull/14883))
- Improved manifest record search for `RemoteFileVendor`. ([#14829](https://github.com/chef/chef/pull/14829))
- Updated the `whatinstalled` action for `dnf_package` resource to target package by name in situations it was previously target providers. ([#14821](https://github.com/chef/chef/pull/14821))

### Licensing

- Updated the warning message for licensing with more information. ([#14795](https://github.com/chef/chef/pull/14795))

### Compliance phase

- Fixed the quiet mode in compliance phase that was failing to suppress CLI output when set to `true`. ([#14817](https://github.com/chef/chef/pull/14817))

## Bug Fixes

- Fixed missing Visual C++ dependency issue for windows habitat package when running Chef Client. ([#14906](https://github.com/chef/chef/pull/14906))
- Fixed licensing issue while running knife bootstrap in airgapped environments. ([#14777](https://github.com/chef/chef/pull/14777))
- Fixed gem installation on Windows which was failing due to long file names. ([#14780](https://github.com/chef/chef/pull/14780))

## Dependency updates

- Pinned `mixlib-log` to  >= 2.0.3, <= 3.1.1. ([#14905](https://github.com/chef/chef/pull/14905))
- Updated Chef Zero to 15.0.17. ([#14904](https://github.com/chef/chef/pull/14904))
- Updated Chef Foundation to v3.2.14. ([#14894](https://github.com/chef/chef/pull/14894))
- Removed the RDoc pin for ~> 6.4.1 since Ruby 3.1.6 already has the updated version. ([#14857](https://github.com/chef/chef/pull/14857))
- Updated train-winrm to ~> 0.2.17. ([#14842](https://github.com/chef/chef/pull/14842))
- Limit `ffi` gem to be no later than 1.17.0. ([#14809](https://github.com/chef/chef/pull/14809))

## Packages


### Items to document
## [v18.6.27](https://github.com/chef/chef/tree/v18.6.27) (2025-03-13)

#### Merged Pull Requests
- chef-zero update for chef-18 and build fixes [#14904](https://github.com/chef/chef/pull/14904) ([tpowell-progress](https://github.com/tpowell-progress))
<!-- latest_release -->

<!-- release_rollup since=18.6.2 -->
### Changes not yet released to stable

#### Merged Pull Requests
- Fix Visual C++ Redistributable dependency issue for windows habitat package [#14906](https://github.com/chef/chef/pull/14906) ([rishichawda](https://github.com/rishichawda)) <!-- 18.7.0 -->
- Pin mixlib-log to >= 2.0.3, <= 3.1.1 [#14905](https://github.com/chef/chef/pull/14905) ([johnmccrae](https://github.com/johnmccrae)) <!-- 18.6.28 -->
- chef-zero update for chef-18 and build fixes [#14904](https://github.com/chef/chef/pull/14904) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.6.27 -->
- Chef::Util::Powershell::PSCredential leaks plaintext on .inspect [#14897](https://github.com/chef/chef/pull/14897) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.6.26 -->
- Backport of #14131 Support Signed-By option for apt repository [#14896](https://github.com/chef/chef/pull/14896) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.6.25 -->
- Updating omnibus and chef-foundation [#14894](https://github.com/chef/chef/pull/14894) ([johnmccrae](https://github.com/johnmccrae)) <!-- 18.6.24 -->
- [Backport 18] Reverse the default for only_record_changes  [#14883](https://github.com/chef/chef/pull/14883) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.6.23 -->
- Pin appbundle-updater gem install to ~&gt; 1.0.36 to avoid hab version [#14870](https://github.com/chef/chef/pull/14870) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.6.22 -->
- [Chef18][Metadata#recipes_from_cookbook_version] Use end_with? [#14837](https://github.com/chef/chef/pull/14837) ([dafyddcrosby](https://github.com/dafyddcrosby)) <!-- 18.6.21 -->
- [Chef18][RemoteFileVendor#get_filename] Do O(1) search for filename [#14835](https://github.com/chef/chef/pull/14835) ([dafyddcrosby](https://github.com/dafyddcrosby)) <!-- 18.6.20 -->
- [Backport 18] Remove rdoc since 3.1.6 has patch version already [#14857](https://github.com/chef/chef/pull/14857) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.6.19 -->
- [Chef18] dnf: ignore sack excludes in &#39;whatinstalled&#39; [#14836](https://github.com/chef/chef/pull/14836) ([dafyddcrosby](https://github.com/dafyddcrosby)) <!-- 18.6.18 -->
- [chef-18] Updating Train-Winrm support [#14842](https://github.com/chef/chef/pull/14842) ([johnmccrae](https://github.com/johnmccrae)) <!-- 18.6.17 -->
- [Chef-18] Correcting missing files error [#14843](https://github.com/chef/chef/pull/14843) ([johnmccrae](https://github.com/johnmccrae)) <!-- 18.6.16 -->
- [chef-18] Updating Train-winrm and other dependencies [#14841](https://github.com/chef/chef/pull/14841) ([johnmccrae](https://github.com/johnmccrae)) <!-- 18.6.15 -->
- Housekeeping changes for Knife [#14831](https://github.com/chef/chef/pull/14831) ([neha-p6](https://github.com/neha-p6)) <!-- 18.6.14 -->
- Changes required for the knife standalone release [#14820](https://github.com/chef/chef/pull/14820) ([ashiqueps](https://github.com/ashiqueps)) <!-- 18.6.13 -->
- Updating rexml to get past a cve [#14823](https://github.com/chef/chef/pull/14823) ([johnmccrae](https://github.com/johnmccrae)) <!-- 18.6.12 -->
- [backport] quiet mode fix for compliance phase [#14817](https://github.com/chef/chef/pull/14817) ([rishichawda](https://github.com/rishichawda)) <!-- 18.6.11 -->
- [CHEF-18381] Fixed the issues with knife bootstrap failing on the airgapped envs [#14777](https://github.com/chef/chef/pull/14777) ([ashiqueps](https://github.com/ashiqueps)) <!-- 18.6.10 -->
- Updated the license warning message [#14795](https://github.com/chef/chef/pull/14795) ([ashiqueps](https://github.com/ashiqueps)) <!-- 18.6.9 -->
- Limit ffi to 1.17.0 max via Ohai bump. [#14809](https://github.com/chef/chef/pull/14809) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.6.8 -->
- try symlink for install (#14799) [#14802](https://github.com/chef/chef/pull/14802) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.6.7 -->
- [Backport] remove EOL&#39;d OS docker tests [#14791](https://github.com/chef/chef/pull/14791) ([Stromweld](https://github.com/Stromweld)) <!-- 18.6.6 -->
- [Chef-18] Shorten the rspec test data file names which end throwing file not found error on windows upon gem installation [#14780](https://github.com/chef/chef/pull/14780) ([neha-p6](https://github.com/neha-p6)) <!-- 18.6.5 -->
- update glob string for chef-log.dll [#14672](https://github.com/chef/chef/pull/14672) ([rishichawda](https://github.com/rishichawda)) <!-- 18.6.4 -->
- Backport the bundle update removal on GA unit spec [#14783](https://github.com/chef/chef/pull/14783) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.6.3 -->
