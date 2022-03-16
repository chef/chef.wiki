## Compliance Phase Improvements
* Fixes for [#12589](https://github.com/chef/chef/pull/12589) for compliance audit-enforcer reporter [#12595](https://github.com/chef/chef/pull/12595)
* Fix inspec waivers in compliance mode [#12523](https://github.com/chef/chef/pull/12523)

## New Resources
* Add train-rest as a dep for target mode [#12633](https://github.com/chef/chef/pull/12633)
* Updated the chef client to retrieve certs from the Windows Cert store. [#12426](https://github.com/chef/chef/pull/12513)
* Adding support to move the client.pem to secure storage [#12518](https://github.com/chef/chef/pull/12518)

## Resource Updates
* Fix multiple regressions in yum_package provider [#12657](https://github.com/chef/chef/pull/12657)
* Bump train-rest to 0.4.2 [#12653](https://github.com/chef/chef/pull/12653)
* Add --always-dump-stacktrace to integration tests that use chef-client [#12615](https://github.com/chef/chef/pull/12615)
* Loosen the win32-api dep to allow for the latest releases [#12614](https://github.com/chef/chef/pull/12614)
* More ruby 3.0 fixes [#12621](https://github.com/chef/chef/pull/12621)
* Validate resource spec passed to subscribes [#12525](https://github.com/chef/chef/pull/12525)
* Avoid calculating etc_chef_dir multiple times on startup [#12581](https://github.com/chef/chef/pull/12581)
* Fix windows hab builds with rake install:local [#12579](https://github.com/chef/chef/pull/12579)
* Make sure network scripts dir exists on alma [#12565](https://github.com/chef/chef/pull/12565)
* net-ftp isn't bundled in Ruby 3.1 anymore so dep on it [#12399](https://github.com/chef/chef/pull/12399)
* Eager load ffi-libarchive to resolve centos-7 failures [#12552](https://github.com/chef/chef/pull/12552)
* Relax dep on diff-lcs now that 1.4.0 regression is fixed [#12534](https://github.com/chef/chef/pull/12534)
* Add constant for ChefServer system user [#12513](https://github.com/chef/chef/pull/12513)
* Chef 18 - Added constant with Server`s docs url [#12539](https://github.com/chef/chef/pull/12539)
* Suppress deprecation warning for chef-client-updater cookbook [#12502](https://github.com/chef/chef/pull/12502)
* Replace links in resource doc examples [#12482](https://github.com/chef/chef/pull/12482)
* User: handle nil home dirs on macOS [#12443](https://github.com/chef/chef/pull/12443)
* chef_client_config: ensure config property directories exist [#12416](https://github.com/chef/chef/pull/12416)
* Fix typo in chef-sleep resource documentation example block [#12441](https://github.com/chef/chef/pull/12441)
* Resolve Performance/RegexpMatch warnings [#12411](https://github.com/chef/chef/pull/12411)
* Resolve Performance/Count warning [#12410](https://github.com/chef/chef/pull/12410)
* Reduce 213 requires from each knife call [#12409](https://github.com/chef/chef/pull/12409)
* Simplify file reads [#12386](https://github.com/chef/chef/pull/12386)

### libarchive
The libarchive resource has been updated to support `zstd` compression in `.zip` files and self-extracting `.rar` files.

## Packaging
- Bundled libffi updated from 3.3.0 to 3.4.2
- Bundled nokogiri updated from 1.12.5 to 1.13.1
* Turn off caching for adhoc pipelines [#12661](https://github.com/chef/chef/pull/12661)
* Add OMNITRUCK_URL dist constant [#12654](https://github.com/chef/chef/pull/12654)
* Stop cleaning the dokken sandbox [#12656](https://github.com/chef/chef/pull/12656)
* Disable knife gem install in kitchen tests [#12618](https://github.com/chef/chef/pull/12618)
* Pin Openssl to 1.1.1m [#12598](https://github.com/chef/chef/pull/12598)
* Switch from centos-8 to almalinux-8 [#12544](https://github.com/chef/chef/pull/12544)
* Add an expeditor corefoundation subscription [#12498](https://github.com/chef/chef/pull/12498)
* Fix ruby cleanup breaking builds [#12440](https://github.com/chef/chef/pull/12440)
* Add Amazon 2022 to our pipeline [#12437](https://github.com/chef/chef/pull/12437)

## Security

