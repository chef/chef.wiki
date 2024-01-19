## Compliance Phase Improvements

## New Resources
* Add installer for Chocolatey itself [PR #14043](https://github.com/chef/chef/pull/14043)

## Resource Updates
* Account for Zypper throwing error 104 for missing packages [PR #14150](https://github.com/chef/chef/pull/14150)
* Add support for `use_inline_powershell` for `powershell_script` [PR #14052](https://github.com/chef/chef/pull/14052) - adds the ability to use the PowerShell DLL instead of a shell out for uses of `powershell_script` in cookbooks. Thanks, [@jaymzjulian](https://github.com/jaymzjulian)
* Add missing description to `windows_service` `load_current_resource` for idempotent check to be successful [PR #14064](https://github.com/chef/chef/pull/14064) Thanks, [@jakauppila](https://github.com/jakauppila)
* Optimize chocolatey when doing large numbers of operations, by batching and caching. [PR #13972](https://github.com/chef/chef/pull/13972) Thanks, [@jaymzjulian](https://github.com/jaymzjulian)
* `feat(ulimits)`: additional ulimit options: add `as`, `cpu`, `maxlogins`, `msgqueue`, `rss`, `sigpending` options to the `user_ulimit` resource. [PR #13394](https://github.com/chef/chef/pull/13394) Thanks, [@chrisminton](https://github.com/chrisminton)
* Enable state tracking on mutating Array operations. [PR #13996](https://github.com/chef/chef/pull/13996) Thanks, [@Annih](https://github.com/Annih)
* Update command aliases documentation [PR #14024](https://github.com/chef/chef/pull/14024) Thanks, [@hunter86bg](https://github.com/hunter86bg)
* Fix invalid CPUQuota value [PR #14011](https://github.com/chef/chef/pull/14011) Thanks, [@blackknight36](https://github.com/blackknight36)
* Adding rockylinux-9 [PR #13898](https://github.com/chef/chef/pull/13898)
* Fix validation on locale-gen to account for the fact that Windows install does not have it on the path [PR #14014](https://github.com/chef/chef/pull/14014)
* Move untag to the node to match tag [PR #13994](https://github.com/chef/chef/pull/13994) Thanks, [@aknarts](https://github.com/aknarts)
* Updated the attribute splitting logic to use field_separator [PR #13956](https://github.com/chef/chef/pull/13956) Thanks, [@ashiqueps](https://github.com/ashiqueps)
* Add new boolean property `anchor_package_regex` to resource `apt_package` resource to ensure the package specifier has to match the whole package name. [PR #13873](https://github.com/chef/chef/pull/13873)
* Add hook to service resource for non-enable-able services [PR #13959](https://github.com/chef/chef/pull/13959) Thanks, [@jaymzh](https://github.com/jaymzh)
* `Chef::CookbookSynchronizer#remove_deleted_files`: Use `Array` instead of `Set` [PR #13941](https://github.com/chef/chef/pull/13941) Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)
* Change `net/http` monkey patch `puts` debug statements to `Chef::Log.debug` [PR #13970](https://github.com/chef/chef/pull/13970)
* fix homebrew path when `which()` returns `false` [PR #13937](https://github.com/chef/chef/pull/13937)
* Use constant for `ChefFS::PathUtils` `regexp_path_separator` [PR #13933](https://github.com/chef/chef/pull/13933) Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)
* Inspect lazy result (was [#13570](https://github.com/chef/chef/pull/13570) started by @steakknife) [PR #13902](https://github.com/chef/chef/pull/13902)

## Packaging
* Update to Chef-Foundation 3.1.20 [PR #14183](https://github.com/chef/chef/pull/14183) - includes loosening of package dependency chain in Solaris to allow for clients with older patch versions than the Solaris builder to still be able to install.

## Security
* Correcting sensitive items being written out [PR #13897](https://github.com/chef/chef/pull/13897)
* Add support for OpenSSL 1.0.2zi [PR #14088](https://github.com/chef/chef/pull/14088)
* `chef_client_config` breaks with `rights` in the current code base [Issue #14170](https://github.com/chef/chef/issues/14170) - [PR #14173](https://github.com/chef/chef/pull/14173)
