## Compliance Phase Improvements

## New Resources

## Resource Updates
* Resource validation should be aware of action property requirements ([#13069](https://github.com/chef/chef/pull/13069)] - Thanks [@sabat](https://github.com/sabat)
* RHSM/Satellite - add option to set release version when using activation keys ([#13352](https://github.com/chef/chef/pull/13352)) - Thanks [@ianl678](https://github.com/ianl678)
* Launchd - added `associated_bundle_identifiers` to provide an optional key which indicates which bundles the Login Items Added by Apps panel associates with the helper executable. ([#13288](https://github.com/chef/chef/pull/13288) - Thanks [@chilcote](https://github.com/chilcote)
* `yum_repository` - add `makecache_fast` property to enable downloading only the minimum required metadata when refreshing the cache. ([#12915](https://github.com/chef/chef/pull/12915)) - Thanks - [@lanky](https://github.com/lanky)


## Packaging

## Security
* Patch for [CVE-2022-29181](https://nvd.nist.gov/vuln/detail/CVE-2022-29181) and [CVS-2022-24836](https://nvd.nist.gov/vuln/detail/CVE-2022-24836) - upgraded to `nokogiri` version `1.13.6`

## Bug Fixes
* FIPS mode breakage in Windows has been resolved. ([#13375](https://github.com/chef/chef/pull/13375))
* Update deprecated `hab sup status` call to `hab sac status` ([#13314](https://github.com/chef/chef/pull/13314)) - Thanks [@gene1wood](https://github.com/gene1wood)!
* Fix indentation error in `yum_helper.py` that was causing `disable` repo options to be ignored unless it appeared last in the `repos` array ([#13327](https://github.com/chef/chef/pull/13327)) - Thanks [@darnaut](https://github.com/darnaut)
* Switch from Boolean to String type as value for the deprecated property option. ([#13350](https://github.com/chef/chef/pull/13350)) Thanks [@jweyer8](https://github.com/jweyer8)
* Update file_system to send back the copy status ([#13107](https://github.com/chef/chef/pull/13107))
