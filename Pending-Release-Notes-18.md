## Compliance Phase Improvements
* [Bump `inspec-core` and `inspec-core-bin` to `5.22.40`](https://github.com/chef/chef/pull/14200) - this picks up [`inspec/inspec#6916`](https://github.com/inspec/inspec/pull/6916) - remove dependency on `active-support` function `blank?`
* [Avoid DeepMergeCache flap in Chef::Node#loaded_recipe](https://github.com/chef/chef/pull/14225) - thanks [@dafyddcrosby](https://github.com/dafyddcrosby)

## Resource Updates
* [Remove deprecated `_blacklist` attributes](https://github.com/chef/chef/pull/14186/files)

## Packaging
* [Add Amazon Linux 2023](https://github.com/chef/chef/pull/14228) as a build target, for `aarch64` and `x86_64` platforms./
* [Fix bigdecimal error with webmock/crack in macOS and AIX builds](https://github.com/chef/chef/pull/14243) - `bigdecimal` is a default gem that has been removed from default gems for 3.4.0, which appears to cause gem resolution conflicts.
* [Unbound `ffi` gem](https://github.com/chef/chef/pull/14199) - allow `ffi` gem to go past `~> 1.15.5` again. Updated to `1.16.3`
