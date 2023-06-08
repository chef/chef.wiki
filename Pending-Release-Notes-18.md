## Compliance Phase Improvements

* Fix slow loading attributes due to regression in `net/http` in Ruby 3.1 [#13745](https://github.com/chef/chef/pull/13745)
* Fix case statement ordering in `convert_value`, prioritizing `ImmutableHash` and `ImmutableArray` over their ancestors `Hash` and `Array`, ensuring return of a value instead of addition of new ones, improving performance. [#13733](https://github.com/chef/chef/pull/13733). Thanks, [dafyddcrosby](https://github.com/dafyddcrosby)
* Fix output of cookbook list/show. `knife cookbook list` now returns a hierarchical JSON instead of a flat array of cookbooks with all versions appended to the string. [#13654](https://github.com/chef/chef/pull/13654) Thanks, [aknarts](https://github.com/aknarts)
* Fix Invalid Memory Object error being output by finalizer due to handle being retrieved as a pointer. [#13677](https://github.com/chef/chef/pull/13677)

## Resource Updates

* Add arm64 support for default binary path (`/opt/homebrew/bin/brew` vs. `/usr/local/bin/brew`) for Homebrew [#13669](https://github.com/chef/chef/pull/13669). Fixes [Issue 13721](https://github.com/chef/chef/issues/13721)
* Set `sudo_password` to fix `sudo_missing_terminal` error in `knife bootstrap` on EL8 [#13636](https://github.com/chef/chef/pull/13636). Fixes [#13271](https://github.com/chef/chef/issues/13271). Thanks, [nikhil2611](https://github.com/nikhil2611)
* Add `efivarfs` to list of non-existent mount devices [#13683](https://github.com/chef/chef/pull/13683). Thanks, [Animeshz](https://github.com/Animeshz)
* `::File::exists?` -> `::File::exist?` in `resource/windows_certificate.rb` to eliminate deprecation warning [#13744](https://github.com/chef/chef/pull/13744)
* feat(apt_repository): Allow specifying arbitrary options. This allows specifying additional options to `apt` repositories, in addition to `trusted` and `arch`. Fulfills [#13727](https://github.com/chef/chef/issues/13727). Thanks, [tmccombs](https://github.com/tmccombs)
* [launchd] Force string values for program_arguments property. launchd behaves oddly (kernel panics) if an integer value is passed to program_arguments. [#13682](https://github.com/chef/chef/pull/13682). Thanks, [gbatye](https://github.com/chef/chef/pull/13682)
* zypper_package: Fix idempotency issue by verifying that the package name listed in the output matches what we are expecting to install. Thanks, [ramereth](https://github.com/ramereth)

## Security

* `chef-powershell` updated to use C++'s `wcscpy_s` instead of `wcscpy` to better protect memory boundaries and prevent buffer overruns. Also resolves `FFI::Yajl` errors for certain Windows use cases (1 vCPU) [#13762](https://github.com/chef/chef/pull/13762)

