
Release Date: 12 December, 2024.

## Security

- [old]- Upgraded Ruby and Ruby Devkit for Windows to address CVEs for Perl, CGI, and curl.
  ([#138](https://github.com/chef/chef-foundation/pull/138)) and ([#1939](https://github.com/chef/omnibus-software/pull/1939))
- [old]-Upgraded Rake to address CVE-2020-8130. ([#14604](https://github.com/chef/chef/pull/14604))
- [old]-Upgraded Webrick 1.8.1 to 1.8.2 to address CVE-2024-47220. ([#14695](https://github.com/chef/chef/pull/14695))
- [old]-Upgrade the RDoc gem to address CVE-2024-27281. ([#14550](https://github.com/chef/chef/pull/14550))

## Improvements

- [old]-Updated the homebrew_cask, homebrew_tap, and homebrew_update resources to support ARM processors. ([#14545](https://github.com/chef/chef/pull/14545))
- [old]-We added a conditional install of OpenSSL on macOS to prevent conflicts with the built-in version. ([#14584](https://github.com/chef/chef/pull/14584))
- [old]-Updated the umask setting to 022 when running Chef Infra Client on hardened systems.
  Previously, it would default to 077 on hardened systems and had to be manually set to 022. ([#14699](https://github.com/chef/chef/pull/14699))

### Licensing

### Compliance phase

- [old]- Updated Chef Inspec to v5.22.58. ([#14622](https://github.com/chef/chef/pull/14622))

## Bug Fixes

- [old]- We fixed the `policy_persist_run_list` property in the chef_client_config resource. Previously, users would get a NoMethodError when using that property. ([#14465](https://github.com/chef/chef/pull/14465))
- [old]- The windows_user_privilege resource now correctly removes a user with the `:remove` action. Previously, an unresolved SID was left behind, which must be removed by other means. ([#14575](https://github.com/chef/chef/pull/14575))

## Dependency updates

- [old]- Updated Ruby to 3.1.6 and OpenSSL to 3.0.9. ([#14627](https://github.com/chef/chef/pull/14627))
- [old]- Updated Ohai to 18.2.4. ([#14619](https://github.com/chef/chef/pull/14619))
- [old]- Updated license_scout to 1.3.15. ([#14606](https://github.com/chef/chef/pull/14606)) ([#14680](https://github.com/chef/chef/pull/14680))
- [old]- Updated Chef Foundation to 3.2.12 ([#14722](https://github.com/chef/chef/pull/14722))
- [old]- Updated Train-Core to 3.12.7. ([#14670](https://github.com/chef/chef/pull/14670))

## Packages

- [old]- We no longer build packages for Windows Server 2012. ([#14683](https://github.com/chef/chef/pull/14683))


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
