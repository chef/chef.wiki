## Compliance Phase Improvements

* Fix slow loading attributes due to regression in `net/http` in Ruby 3.1 [#13745](https://github.com/chef/chef/pull/13745)
* Fix case statement ordering in `convert_value`, prioritizing `ImmutableHash` and `ImmutableArray` over their ancestors `Hash` and `Array`, ensuring return of a value instead of addition of new ones, improving performance. [#13733](https://github.com/chef/chef/pull/13733). Thanks, [dafyddcrosby](https://github.com/dafyddcrosby)

## New Resources

## Resource Updates

* Add arm64 support for default binary path (`/opt/homebrew/bin/brew` vs. `/usr/local/bin/brew`) for Homebrew [#13669](https://github.com/chef/chef/pull/13669)
* Set `sudo_password` to fix `sudo_missing_terminal` error in `knife bootstrap` on EL8 [#13636](https://github.com/chef/chef/pull/13636). Fixes [#13271](https://github.com/chef/chef/issues/13271). Thanks, [nikhil2611](https://github.com/nikhil2611)
* Add `efivarfs` to list of non-existent mount devices [#13683](https://github.com/chef/chef/pull/13683). Thanks, [Animeshz](https://github.com/Animeshz)


## Packaging

## Security

* `chef-powershell` updated to use C++'s `wcscpy_s` instead of `wcscpy` to better protect memory boundaries and prevent buffer overruns. Also resolves `FFI::Yajl` errors for certain Windows use cases (1 vCPU) [#13762](https://github.com/chef/chef/pull/13762)

