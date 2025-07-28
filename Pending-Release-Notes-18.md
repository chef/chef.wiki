## Compliance Phase Improvements

## New Resources

## Resource Updates
- We're moving to Ruby 3.1.7 for Chef-18. This PR verifies that version and ensures that there are no pending CVE's. #15144](https://github.com/chef/chef/pull/15144)
- Chef-18 previously was not handling Ohai custom plug-ins correctly. The plug name would cause an Attribute Not Found error. Correcting CHEF-11588 - busted custom ohai plugins [#15115](https://github.com/chef/chef/pull/15115)
- Chef-18 removed support for activesupport ".present?" method. [#15108](https://github.com/chef/chef/pull/15108)


## Packaging

## Security
- Chef-18 now supports the OpenSSL Ruby Gem version 3.3.0. [#15147](https://github.com/chef/chef/pull/15147)
- We updated our URI dependency to 1.0.3. [#15131](https://github.com/chef/chef/pull/15131)
- Chef-Zero was updated to pull in dependency changes to overcome CVEs. [#15117](https://github.com/chef/chef/pull/15117)




- [Chef 18] Support JSON recipes [#15106](https://github.com/chef/chef/pull/15106) ([dafyddcrosby](https://github.com/dafyddcrosby)) <!-- 18.7.28 -->
- backport #14868 for Chef 18 [#15091](https://github.com/chef/chef/pull/15091) ([fretb](https://github.com/fretb)) <!-- 18.7.27 -->
- Bug fix for apt_repository when creating a new keyring (#15008) [#15043](https://github.com/chef/chef/pull/15043) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.7.26 -->
- Updating Github to use Windows 2025 [#15096](https://github.com/chef/chef/pull/15096) ([johnmccrae](https://github.com/johnmccrae)) <!-- 18.7.25 -->
- Backport of PR 15098 - Use chef/ vs. removed skylerto/ package in hab for tests [#15099](https://github.com/chef/chef/pull/15099) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.7.24 -->
- Adding explicit loads for net/http [#15097](https://github.com/chef/chef/pull/15097) ([johnmccrae](https://github.com/johnmccrae)) <!-- 18.7.23 -->
- Add Support Ubuntu-2404 [#15062](https://github.com/chef/chef/pull/15062) ([poorndm](https://github.com/poorndm)) <!-- 18.7.22 -->
- backport #14919 for Chef 18 [#15069](https://github.com/chef/chef/pull/15069) ([fretb](https://github.com/fretb)) <!-- 18.7.21 -->
- Rocky 9 backport [#15072](https://github.com/chef/chef/pull/15072) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.7.20 -->
- Disable pre build tests for ssl hack [#15063](https://github.com/chef/chef/pull/15063) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.7.19 -->
- Add test of loading of ssl_env_hack.rb and fix. [#15040](https://github.com/chef/chef/pull/15040) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.7.18 -->
- Fix dearmoring idempotency backport [#15056](https://github.com/chef/chef/pull/15056) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.7.17 -->
- [chef-18] update chef foundation to 3.2.23 [#15054](https://github.com/chef/chef/pull/15054) ([rishichawda](https://github.com/rishichawda)) <!-- 18.7.16 -->
- Update Gemfile.lock to 5.22.80 [#15042](https://github.com/chef/chef/pull/15042) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.7.15 -->
- Remove broken Resource Reporter spec from CHEF-9126 work that is fill… [#15034](https://github.com/chef/chef/pull/15034) ([tpowell-progress](https://github.com/tpowell-progress)) <!-- 18.7.14 -->
- Updating builders to switch to the stable channel [#15032](https://github.com/chef/chef/pull/15032) ([johnmccrae](https://github.com/johnmccrae)) <!-- 18.7.13 -->
- Updating the builders to pull from the stable channel [#15023](https://github.com/chef/chef/pull/15023) ([johnmccrae](https://github.com/johnmccrae)) <!-- 18.7.12 -->
- [chef-18] Backport temporary bandaid to fix choco spec failures in GHA [#15005](https://github.com/chef/chef/pull/15005) ([neha-p6](https://github.com/neha-p6)) <!-- 18.7.11 -->