## Compliance Phase Improvements

* Fix slow loading attributes due to regression in `net/http` in Ruby 3.1 [#13745](https://github.com/chef/chef/pull/13745)
* Fix case statement ordering in `convert_value`, prioritizing `ImmutableHash` and `ImmutableArray` over their ancestors `Hash` and `Array`, ensuring return of a value instead of addition of new ones, improving performance. [#13733](https://github.com/chef/chef/pull/13733). Thanks, [dafyddcrosby](https://github.com/dafyddcrosby)
* Fix output of cookbook list/show. `knife cookbook list` now returns a hierarchical JSON instead of a flat array of cookbooks with all versions appended to the string. [#13654](https://github.com/chef/chef/pull/13654) Addresses issue [#13653](https://github.com/chef/chef/issues/13653)Thanks, [aknarts](https://github.com/aknarts)
* Fix Invalid Memory Object error being output by finalizer due to handle being retrieved as a pointer. [#13677](https://github.com/chef/chef/pull/13677)

## Resource Updates

* Add arm64 support for default binary path (`/opt/homebrew/bin/brew` vs. `/usr/local/bin/brew`) for Homebrew [#13669](https://github.com/chef/chef/pull/13669). Fixes [Issue 13721](https://github.com/chef/chef/issues/13721)
* Set `sudo_password` to fix `sudo_missing_terminal` error in `knife bootstrap` on EL8 [#13636](https://github.com/chef/chef/pull/13636). Fixes [#13271](https://github.com/chef/chef/issues/13271). Thanks, [nikhil2611](https://github.com/nikhil2611)
* Add `efivarfs` to list of non-existent mount devices [#13683](https://github.com/chef/chef/pull/13683). Thanks, [Animeshz](https://github.com/Animeshz)
* `::File::exists?` -> `::File::exist?` in `resource/windows_certificate.rb` to eliminate deprecation warning [#13744](https://github.com/chef/chef/pull/13744)
* feat(apt_repository): Allow specifying arbitrary options. This allows specifying additional options to `apt` repositories, in addition to `trusted` and `arch`. Fulfills [#13727](https://github.com/chef/chef/issues/13727). Thanks, [tmccombs](https://github.com/tmccombs)
* [launchd] Force string values for program_arguments property. launchd behaves oddly (kernel panics) if an integer value is passed to program_arguments. [#13682](https://github.com/chef/chef/pull/13682). Thanks, [gbatye](https://github.com/gbatye)
* zypper_package: Fix idempotency issue by verifying that the package name listed in the output matches what we are expecting to install. [#13691](https://github.com/chef/chef/pull/13691) Thanks, [ramereth](https://github.com/ramereth)
* Setting the sudo_password to fix the sudo_missing_terminal error for latest versions of EL8 [#13636](https://github.com/chef/chef/pull/13636).
* Fix windows_security_policy resource fails when username of the user running the converge includes a space [#13791](https://github.com/chef/chef/issues/13791) PR [#13809](https://github.com/chef/chef/pull/13809). Addresses issue [#13791](https://github.com/chef/chef/issues/13791) Thanks, [jwdean](https://github.com/jwdean)
* Update choco calls for version 2.0 [#13833](https://github.com/chef/chef/pull/13833), resolves [#13751](https://github.com/chef/chef/issues/13751)
* Prevent `TypeError` in `yum_repository.rb` [#13830](https://github.com/chef/chef/pull/13830). Related issue [#13829](https://github.com/chef/chef/issues/13829). Thanks, [chouetz](https://github.com/chouetz)
* Add support for recursive, in-cookbook resource partials [#13092](https://github.com/chef/chef/pull/13092). Thanks, [tecracer-theinen](https://github.com/tecracer-theinen)
* `StateTracking#send_reset_cache` - Remove redundant `nil` check [#13838](https://github.com/chef/chef/pull/13838). Thanks, [dafyddcrosby](https://github.com/dafyddcrosby)
* `AttrArray#<<`: Use __path__ when invalidating cache [#13844](https://github.com/chef/chef/pull/13844). Thanks, [dafyddcrosby](https://github.com/dafyddcrosby)
* `chef-powershell` update to use a "store" callback in Ruby to store the data. [#13860](https://github.com/chef/chef/pull/13860)
* Add Rocky Linux 8 [#13867](https://github.com/chef/chef/pull/13867)

# Security
* Update OpenSSL to 1.0.2zf [#13890](https://github.com/chef/chef/pull/13890)