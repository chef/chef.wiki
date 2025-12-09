## Improvements
* Add sudo capabilities to Target Mode [#15015](https://github.com/chef/chef/pull/15015) 
* Support arbitrary channel names in snap_package [#14950](https://github.com/chef/chef/pull/14950) 
* Add oci? (Oracle Cloud) helper [#14902](https://github.com/chef/chef/pull/14902)
* Added nil check for current_record in resource skipped [#14582](https://github.com/chef/chef/pull/14582)
* Add cgroup attribute to execute module [#14848](https://github.com/chef/chef/pull/14848)
* Support Signed-By option for apt repository [#14131](https://github.com/chef/chef/pull/14131)
* Added deb installer for chef infra-client [#14775](https://github.com/chef/chef/pull/14775)
* Update mixlib-shellout to fully support Target Mode [#14807](https://github.com/chef/chef/pull/14807)
* Fixes for yum packages and various other failing resources for Target Mode [#14786](https://github.com/chef/chef/pull/14786)
* performance improvement [RemoteFileVendor#get_filename] only do one files_for [#14705](https://github.com/chef/chef/pull/14705)
* Generic Target Mode [#14397](https://github.com/chef/chef/pull/14397)
* Enhance resource inspector to understand LWRP files containing multiple resources [#14546](https://github.com/chef/chef/pull/14546)
* Strip spaces from apt_repository repo_name. [#14470](https://github.com/chef/chef/pull/14470)
* Support JSON recipes [#15094](https://github.com/chef/chef/pull/15094)
* Support multiple target nodes in Target Node [#15467](https://github.com/chef/chef/pull/15467)
* Upgrade to ruby 3.4.2
* Added Vault support for Target Mode

## Bug fixes
* Fix JSON::GeneratorError if a large binary file fed to ResourceReporter [#15332](https://github.com/chef/chef/pull/15332)
* Only call instance_variable_name once [#15328](https://github.com/chef/chef/pull/15328)]
* Ohai.config is an empty hash the first time a reload is called [#15295](https://github.com/chef/chef/pull/15295)
* Ohai custom plug-ins Chef-11588 [#15090](https://github.com/chef/chef/pull/15090)
* fix: apt_repository gpg key import for newer APT versions [#15220](https://github.com/chef/chef/pull/15220)
* fix: multiple apt_repos with same key url should be signed-by [#15218](https://github.com/chef/chef/pull/15218)
* fix(apt_repository): Use import instead of dearmor to import key from url [#15209](https://github.com/chef/chef/pull/15209)
* fix(apt_repository): Don&#39;t set signed-by if there is no key to use [#15207](https://github.com/chef/chef/pull/15207)
* Fix ffi-libarchive load error from habitat package on windows [#15149](https://github.com/chef/chef/pull/15149)
* Fix dearmoring idempotency [[#15044](https://github.com/chef/chef/pull/15044)](https://github.com/chef/chef/pull/15044)
* Bug fix for apt_repository when creating a new keyring [#15008](https://github.com/chef/chef/pull/15008)
* fix: ensure apt_repository keys are always dearmored [#14944](https://github.com/chef/chef/pull/14944)
* Knife supermarket share error when cookbook exists [#14876](https://github.com/chef/chef/pull/14876)
* prevent reporting of enormous registry key values. Allow the suppression of other values in a key for the &quot;before&quot; report [#14767](https://github.com/chef/chef/pull/14767)
* dnf: ignore sack excludes in &#39;whatinstalled&#39; [#14821](https://github.com/chef/chef/pull/14821)
* ohai resource: ensure fix_automatic_attributes is called [#14761](https://github.com/chef/chef/pull/14761) 
* fix: file lock on archive_file. Release file handles after extraction [#14770](https://github.com/chef/chef/pull/14770)
* Fix for error when &#39;chef-vault&#39; attr undefined [#14811](https://github.com/chef/chef/pull/14811)
* Fix `knife user create` with provided `--user-key` [#14682](https://github.com/chef/chef/pull/14682)
* Clear user privileges before deleting user in Windows (#14575) [#14581](https://github.com/chef/chef/pull/14581)]
* ARM Fix issues with multiple homebrew binaries [#14544](https://github.com/chef/chef/pull/14544)

## Compliance Phase
* Fix handling of frozen_string_literals [#15363](https://github.com/chef/chef/pull/15363)
* fix compliance phase reporting when quiet mode is set to true [#14779](https://github.com/chef/chef/pull/14779)

## Other Things
* Only run docker TKE and -fips builds if a non-forked repo [#15487](https://github.com/chef/chef/pull/15487)
* Enforce description content for PRs [#15456](https://github.com/chef/chef/pull/15456)

## Resource updates
* CHEF-20594: Add comprehensive documentation for REST resource [#15461](https://github.com/chef/chef/pull/15461)
* remove uuidtools from lockfile [#15351](https://github.com/chef/chef/pull/15351)
* Delete osx_profile resource. [#15184](https://github.com/chef/chef/pull/15184)
* json/yml recipes - [recipe#from_hash] Add include_recipes key [#15299](https://github.com/chef/chef/pull/15299)
* Dedupe membership when modifying group. [#14987](https://github.com/chef/chef/pull/14987)
* performance improvement - [ChefRepositoryFileSystemCookbookEntry] Add `any_children?` method [#15244](https://github.com/chef/chef/pull/15244)
* [CHEF-21785] Updated the knife ec backup to preserve the frozen cookbook status [#15204](https://github.com/chef/chef/pull/15204)
* adds environment properties to apt_package, dnf_package and yum_package [[#14868](https://github.com/chef/chef/pull/14868)](https://github.com/chef/chef/pull/14868)
* Use in-place mutations [#15061](https://github.com/chef/chef/pull/15061)
* [ChefRepositoryFileSystemCookbookEntry#can_have_child] Save an allocation [#15060](https://github.com/chef/chef/pull/15060)
* performance improvement - [RemoteFileVendor#get_filename] Do O(1) search for filename [#14829](https://github.com/chef/chef/pull/14829)

## Packages
* Catch accidental changes to the chef gems in Gemfile.lock [#15446](https://github.com/chef/chef/pull/15446). Occasionally chef gem specs in the Gemfile.lock get modified to be out of sync with the current version. This will flag PRs that have that problem. Can be appeased by manual-update in the PR description.
* Updating the OpenSSL gem to 3.3.2 [#15448](https://github.com/chef/chef/pull/15448)
* Test recipes using test-kitchen-enterprise on docker containers [#15401](https://github.com/chef/chef/pull/15401)
* No longer supporting Intel-based Macs. Remove macos-15-intel due to corefoundation gem issue [#15352](https://github.com/chef/chef/pull/15352)
* Move build_query outside of with_helper block [#15059](https://github.com/chef/chef/pull/15059)
* removing kernel 2 support [#14595](https://github.com/chef/chef/pull/14595)
* Reducing the list of esoteric platforms [#14586](https://github.com/chef/chef/pull/14586)

## Dependency Updates
* Rebased and squashed Ruby 3.4 Upgrade (from 15148) with unrelated/separable changes extracted to main [#15379](https://github.com/chef/chef/pull/15379)
* update chef-powershell gem to 18.6.6 [#15426](https://github.com/chef/chef/pull/15426)
* Updating chef-zero, and rest-client [#15419](https://github.com/chef/chef/pull/15419)

## Security
* CHEF-3854: Replace YAML.load_stream with regex for security [#15477](https://github.com/chef/chef/pull/15477)
* bundle update --conservative rack to 3.2.4 [#15441](https://github.com/chef/chef/pull/15441)
* Updating uri to get past a CVE [#15138](https://github.com/chef/chef/pull/15138) 
* Add support for secrets in credentials file [#15064](https://github.com/chef/chef/pull/15064)
* Chef::Util::Powershell::PSCredential leaks plaintext on .inspect [#14887](https://github.com/chef/chef/pull/14887)
* updating webrick to overcome a CVE [#14698](https://github.com/chef/chef/pull/14698) 
* port rdoc vulnerability update from chef 18 [#14648](https://github.com/chef/chef/pull/14648)
* CVE update [#14596](https://github.com/chef/chef/pull/14596)


