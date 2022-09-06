## Compliance Phase Improvements


## New Resources

### REST Resource

Added with [PR #12755](https://github.com/chef/chef/pull/12755)

This creates a resource partial that can be used in a custom resource like this:


```ruby
  use "core::rest_resource"

  provides :rest_resource_by_query, target_mode: true

  property :address, String, required: true
  property :prefix, Integer, required: true
  property :gateway, String

  rest_api_collection "/api/v1/addresses"
  rest_api_document   "/api/v1/address/?ip={address}"
  rest_property_map({
    address: "address",
    prefix: "prefix",
    gateway: "gateway",
  })

```

This adds REST operations to the Resources DSL using target mode via the [train-rest](https://github.com/tecracer-chef/train-rest) gem.

This also extends the use partial declaration to pull `core::` partials out of `lib/chef/resource/core_partials` which could be extended in the future for any similar kinds of differently-flavored resources while still keeping them custom resources and allowing use from within the custom resource DSL without using inheritance.

## Resource Updates
* Enable `unified_mode` by default [#12692](https://github.com/chef/chef/pull/12692) 
* Windows Pagefile Resource refactored in fixing tests in [#13009](https://github.com/chef/chef/pull/13009) 
* Zypper package source property addition [#12182](https://github.com/chef/chef/pull/12182) 
* Secret DSL no longer labeled as beta [#12925](https://github.com/chef/chef/pull/12925) 
* Add expire and inactive options to linux user resource [#11659](https://github.com/chef/chef/pull/11659)
* SELinux integration [#12694](https://github.com/chef/chef/pull/12694) 
* update chef client launchd to run at load (Improve chef_client_launchd resource to start the chef client service without system restart) [#12706](https://github.com/chef/chef/pull/12706)

## Added Support
* Windows 11 identified correctly [#12919](https://github.com/chef/chef/pull/12919)
* AlmaLinux-8 [#12544](https://github.com/chef/chef/pull/12544)
* Amazon 2022 [#12437](https://github.com/chef/chef/pull/12437) 

## Dropped Support
* Windows 8 
* 32-bit Windows
* CentOS-8 (Replaced with AlmaLinux-8) [#12544](https://github.com/chef/chef/pull/12544)

## Packaging
* license_scout 1.0 -> 1.3 [#12992](https://github.com/chef/chef/pull/12992)
* Windows versions now built on UCRT [#12959](https://github.com/chef/chef/pull/12959)
* ncurses 5.9 -> 6.3 [#12953](https://github.com/chef/chef/pull/12953)
* libxml2 2.9.10 -> 2.9.13 ; libxslt 1.1.14 -> 1.1.15  [#12752](https://github.com/chef/chef/pull/12752) 
* Loosen the win32-api dep to allow for the latest releases [#12614](https://github.com/chef/chef/pull/12614) 
* Relax dep on diff-lcs to not 1.4.0 and < 1.6.0 [#12534](https://github.com/chef/chef/pull/12534) 

## Security
* Fixed sensitive properties unsuppressed content issue. PR [#13014](https://github.com/chef/chef/pull/13014) Issue [#12359](https://github.com/chef/chef/issues/12359)
* Migrate pem storage to Certificate Store for Windows [#12910](https://github.com/chef/chef/pull/12910), [#12640](https://github.com/chef/chef/pull/12640), [#12426](https://github.com/chef/chef/pull/12426),   , [#12518](https://github.com/chef/chef/pull/12518)  

## Progress / Chef changes
* Add AIX-7.3 to Build Matrix [#13058](https://github.com/chef/chef/pull/13058) 
* Migrate pem storage to Certificate Store for Windows [#12910](https://github.com/chef/chef/pull/12910), [#12640](https://github.com/chef/chef/pull/12640), [#12426](https://github.com/chef/chef/pull/12426),   , [#12518](https://github.com/chef/chef/pull/12518)  
* chef_client_config: ensure config property directories exist [#12416](https://github.com/chef/chef/pull/12416) 

## Community PRs
* Add rubygems_url property to chef_client_config resource [#12724](https://github.com/chef/chef/pull/12724) Thanks to ([DecoyJoe](https://github.com/DecoyJoe))
* avoid coercion to block for new plist file content, fix adding a new dictionary [#12680](https://github.com/chef/chef/pull/12680) Thanks to ([jazaval](https://github.com/jazaval)) 
* Add OMNITRUCK_URL dist constant [#12654](https://github.com/chef/chef/pull/12654) Thanks to ([ramereth](https://github.com/ramereth))


## Bug fixes
* Fixed sensitive properties unsuppressed content issue. PR [#13014](https://github.com/chef/chef/pull/13014) Issue [#12359](https://github.com/chef/chef/issues/12359)
* Use dist constant when invoking knife configure [#12926](https://github.com/chef/chef/pull/12926) [External issue](https://gitlab.com/cinc-project/distribution/workstation/-/issues/22)
* mounting cifs shares with spaces [#11626](https://github.com/chef/chef/pull/11626) 
* Fix cron_d job name character set [#12377](https://github.com/chef/chef/pull/12377) 
* Stop executing locale-gen on every chef run by adding -h flag [#12833](https://github.com/chef/chef/pull/12833) 
* Updating authenticator.rb to correct for random invalid password creation [#12980](https://github.com/chef/chef/pull/12980) 
* Fix error 'error validating X-Vault-AWS-IAM-Server-ID header: missing header X-Vault-AWS-IAM-Server-ID' in Hashi Vault secret manager for AWS IAM auth method [#12956](https://github.com/chef/chef/pull/12956) 
* Knife upload: bad error message when a recipe has a syntax error [#11678](https://github.com/chef/chef/pull/11678)
* rhsm_register does not flush chef internal package cache after registering PR [#12828](https://github.com/chef/chef/pull/12828), Issue [#12829](https://github.com/chef/chef/issues/12829)
* handling exception for compliance phase error during chef spec run [#12830](https://github.com/chef/chef/pull/12830) Customer bug [#671](https://github.com/chef/customer-bugs/issues/671)
* Updates for the chef_client_config resource to properly quote output [#12732](https://github.com/chef/chef/pull/12732) 
* Fix attribute performance issues in node.read [#12742](https://github.com/chef/chef/pull/12742)
* Package resource was calling a non-existent `error` method [#12722](https://github.com/chef/chef/pull/12722) 
* Fix PEM file generation when user is created [#12619](https://github.com/chef/chef/pull/12619), Issue [chef-workstation#2505](https://github.com/chef/chef-workstation/issues/2505) 
* Fix multiple regressions in yum_package provider [#12657](https://github.com/chef/chef/pull/12657), This fixes regressions from [#10823](https://github.com/chef/chef/pull/10823) Closes [#12557](https://github.com/chef/chef/issues/12557) addresses [chef/customer-bugs#602](https://github.com/chef/customer-bugs/issues/602) and [chef/customer-bugs#599](https://github.com/chef/customer-bugs/issues/599)
* fixes for [#12589](https://github.com/chef/chef/issues/12589) for compliance audit-enforcer reporter [#12595](https://github.com/chef/chef/pull/12595) 
* Validate resource spec passed to subscribes [#12525](https://github.com/chef/chef/pull/12525) 
* Avoid calculating etc_chef_dir multiple times on startup [#12581](https://github.com/chef/chef/pull/12581) 
* Make sure network scripts dir exists on alma [#12565](https://github.com/chef/chef/pull/12565) 
* Fix inspec waivers in compliance mode [#12523](https://github.com/chef/chef/pull/12523)

## Dependency updates
* license_scout 1.0 -> 1.3 [#12992](https://github.com/chef/chef/pull/12992)
* Windows versions now built on UCRT [#12959](https://github.com/chef/chef/pull/12959)
* ncurses 5.9 -> 6.3 [#12953](https://github.com/chef/chef/pull/12953)
* libxml2 2.9.10 -> 2.9.13 ; libxslt 1.1.14 -> 1.1.15  [#12752](https://github.com/chef/chef/pull/12752) 
* Loosen the win32-api dep to allow for the latest releases [#12614](https://github.com/chef/chef/pull/12614) 
* Relax dep on diff-lcs to not 1.4.0 and < 1.6.0 [#12534](https://github.com/chef/chef/pull/12534)
* Use new msys2 based devkit for windows [#13097](https://github.com/chef/chef/pull/13097)
