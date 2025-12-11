## Compliance Phase Improvements

## New Resources

## Resource Updates
* Feature/update multi_json [#15421](https://github.com/chef/chef/pull/15421)
* Performance Improvement: Assign #path call to variable [#15485](https://github.com/chef/chef/pull/15485)
* Backport - Added -a or --all-users to show all user details in user list command [#15494](https://github.com/chef/chef/pull/15494)
* Pull in latest chef to knife lockfile [#15490](https://github.com/chef/chef/pull/15490)

## Packaging
* Ensure that changes to the Gemfile.lock are reported to the user [#15429](https://github.com/chef/chef/pull/15429)
* Catch accidental changes to the chef gems in Gemfile.lock (#15446) [#15453](https://github.com/chef/chef/pull/15453)
* Deprecate MacOS 12 x86 and use MacOS 13 ARM as builders [#15415](https://github.com/chef/chef/pull/15415)
* Remove direct dependency on activesupport [#15472](https://github.com/chef/chef/pull/15472) 

## Security
* [CVE-2025-61770](https://nvd.nist.gov/vuln/detail/CVE-2025-61770) Update rack to 3.2.4 [#15439](https://github.com/chef/chef/pull/15439)
* [CVE-2025-24294](https://www.ruby-lang.org/en/news/2025/07/08/dos-resolv-cve-2025-24294/) Update the Resolv gem (0.2.1) [#15459](https://github.com/chef/chef/pull/15459)
* [CVE-2025-58767](https://nvd.nist.gov/vuln/detail/CVE-2025-58767) Remove vulnerable rexml bundled gems [#15462](https://github.com/chef/chef/pull/15462)
* [CVE-2025-61594](https://www.ruby-lang.org/en/news/2025/10/07/uri-cve-2025-61594/) remove old uri [#15475](https://github.com/chef/chef/pull/15475)
* Backport of #15477- fix(security): Replace YAML.load_stream to prevent deserialization attacks (CHEF-3854) [#15466](https://github.com/chef/chef/pull/15466)
* Updating Blackduck to get SBOM properly created and uploaded [#15502](https://github.com/chef/chef/pull/15502)

