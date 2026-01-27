## Key Features
* Now supporting Ruby 3.4.8
* Updated support for OpenSSL - version 3.5.4
* NEW - Adding "Target Mode" to let you run chef on nodes that don't have the client already installed, can work against that only have ssh access
* Chef-19 is built entirely on Habitat, no more traditional omnibus builds.
* Chef-19 Supports x86_64 builds for Linux and Windows only. Other OS and Processor support is coming soon.
* Chef Infra Client 19 will be the long-term support (LTS) version
* Test Kitchen Enterprise will be a foundational development tool for testing cookbooks and profiles across versions of Chef Infra Client. Chef InSpec will be fully supported by Chef in a modularized Chef Workstation toolkit.
* Infra Client 19 and Test Kitchen Enterprise will utilize standard licensing for commercial, community, and trial customers.
* Chef InSpec resource packs will be modularized to yield enhanced performance
* The Chef Infra Client migration tool installs and upgrades from previous versions to Chef Infra 19, supporting side-by-side installations.
* Omnibus builds aren’t provided for Infra Client and associated tools.
* OS-native and Habitat-based packaging are provided.

## Improvements
* Added support for Ruby 3.4.8 [#15542](https://github.com/chef/chef/pull/15542)
* Add sudo capabilities to Target Mode [#15015](https://github.com/chef/chef/pull/15015) (Thanks, [@thheinen](https://github.com/thheinen)!) 
* Support arbitrary channel names in snap_package [#14950](https://github.com/chef/chef/pull/14950) (Thanks, [@williamtheaker](https://github.com/williamtheaker)!) 
* Add oci? (Oracle Cloud) helper [#14902](https://github.com/chef/chef/pull/14902) (Thanks, [@wormsik](https://github.com/wormsik)!)
* Added nil check for current_record in resource skipped [#14582](https://github.com/chef/chef/pull/14582) (Thanks, [@jamespdo](https://github.com/jamespdo)!)
* Add cgroup attribute to execute module [#14848](https://github.com/chef/chef/pull/14848) (Thanks, [@ImanolBarba](https://github.com/ImanolBarba)!)
* Support Signed-By option for apt repository [#14131](https://github.com/chef/chef/pull/14131) (Thanks, [@tmccombs](https://github.com/tmccombs)!)
* Added deb installer for chef infra-client [#14775](https://github.com/chef/chef/pull/14775)
* Update mixlib-shellout to fully support Target Mode [#14807](https://github.com/chef/chef/pull/14807)
* Fixes for yum packages and various other failing resources for Target Mode [#14786](https://github.com/chef/chef/pull/14786) (Thanks, [@thheinen](https://github.com/thheinen)!)
* performance improvement [RemoteFileVendor#get_filename] only do one files_for [#14705](https://github.com/chef/chef/pull/14705) (Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)!)
* Generic Target Mode [#14397](https://github.com/chef/chef/pull/14397) (Thanks, [@thheinen](https://github.com/thheinen)!)
* Enhance resource inspector to understand LWRP files containing multiple resources [#14546](https://github.com/chef/chef/pull/14546) (Thanks, [@jaymzjulian](https://github.com/jaymzjulian)!)
* Strip spaces from apt_repository repo_name. [#14470](https://github.com/chef/chef/pull/14470) (Thanks, [@williamtheaker](https://github.com/williamtheaker)!)
* Support JSON recipes [#15094](https://github.com/chef/chef/pull/15094) (Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)!)
* Support multiple target nodes in Target Node [#15467](https://github.com/chef/chef/pull/15467)
* Added Vault support for Target Mode. [#15064](https://github.com/chef/chef/pull/15064) (Thanks, [@thheinen](https://github.com/thheinen)!)
* Clean up prompt_n deprecation warnings on newer ruby [#15574](https://github.com/chef/chef/pull/15574)
* [FileAccessControl] Reduce Securable object usage [#15457](https://github.com/chef/chef/pull/15457) (Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)!)
* [File#load_current_resource] assign #path call to variable [#15484](https://github.com/chef/chef/pull/15484) (Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)!)
* Added -a or --all-users to show all user details in user list command [#15493](https://github.com/chef/chef/pull/15493)
* add property to specify strings used to determine registration status in rhsm_register [#15513](https://github.com/chef/chef/pull/15513) (Thanks, [@dschlenk](https://github.com/dschlenk)!)
* remove activesupport from chef main [#15492](https://github.com/chef/chef/pull/15492)
* cleaning up lint_roller after cookstyle installs [#15509](https://github.com/chef/chef/pull/15509)

## Bug fixes
* Fix JSON::GeneratorError if a large binary file fed to ResourceReporter [#15332](https://github.com/chef/chef/pull/15332)
* Only call instance_variable_name once [#15328](https://github.com/chef/chef/pull/15328) (Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)!)]
* Ohai.config is an empty hash the first time a reload is called [#15295](https://github.com/chef/chef/pull/15295) (Thanks, [@dschlenk](https://github.com/dschlenk)!)
* fix:chef ohai resource has an issue where it does not load custom ohai plug-ins. [#15090](https://github.com/chef/chef/pull/15090)
* fix: apt_repository gpg key import for newer APT versions [#15220](https://github.com/chef/chef/pull/15220) (Thanks, [@fretb](https://github.com/fretb)!)
* fix: multiple apt_repos with same key url should be signed-by [#15218](https://github.com/chef/chef/pull/15218) (Thanks, [@fretb](https://github.com/fretb)!)
* fix(apt_repository): Use import instead of dearmor to import key from url [#15209](https://github.com/chef/chef/pull/15209) (Thanks, [@tmccombs](https://github.com/tmccombs)!)
* fix(apt_repository): Don&#39;t set signed-by if there is no key to use [#15207](https://github.com/chef/chef/pull/15207) (Thanks, [@tmccombs](https://github.com/tmccombs)!)
* Fix ffi-libarchive load error from habitat package on windows [#15149](https://github.com/chef/chef/pull/15149)
* Fix dearmoring idempotency [#15044](https://github.com/chef/chef/pull/15044)
* Bug fix for apt_repository falsely returning true when creating a new keyring [#15008](https://github.com/chef/chef/pull/15008) (Thanks, [@leklund](https://github.com/leklund)!)
* fix: ensure apt_repository keys are always dearmored [#14944](https://github.com/chef/chef/pull/14944) (Thanks, [@Fil0sOFF](https://github.com/Fil0sOFF)!)
* Knife supermarket share error when cookbook exists [#14876](https://github.com/chef/chef/pull/14876)
* prevent reporting of enormous registry key values. Allow the suppression of other values in a key for the &quot;before&quot; report [#14767](https://github.com/chef/chef/pull/14767)
* fix: Whatsinstalled returning erroneous package names [#14821](https://github.com/chef/chef/pull/14821) (Thanks, [@vmagro](https://github.com/vmagro)!)
* ohai resource: ensure fix_automatic_attributes is called [#14761](https://github.com/chef/chef/pull/14761) (Thanks, [@mattp-](https://github.com/mattp-)!) 
* fix: file lock on archive_file. Release file handles after extraction [#14770](https://github.com/chef/chef/pull/14770) (Thanks, [@nielsbuus](https://github.com/nielsbuus)!)
* Fix for error when &#39;chef-vault&#39; attr undefined [#14811](https://github.com/chef/chef/pull/14811) (Thanks, [@freakinhippie](https://github.com/freakinhippie)!)
* Fix `knife user create` with provided `--user-key` [#14682](https://github.com/chef/chef/pull/14682) (Thanks, [@drewhammond](https://github.com/drewhammond)!)
* Clear user privileges before deleting user in Windows (#14575) [#14581](https://github.com/chef/chef/pull/14581)
* ARM Fix issues with multiple homebrew binaries [#14544](https://github.com/chef/chef/pull/14544)
* Correcting Frozen Hash errors [#15539](https://github.com/chef/chef/pull/15539)
* Raise FileTypeMismatch when directory :create encounters a file [#15559](https://github.com/chef/chef/pull/15559) (Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)!)
* Escape interpolation in git resource doc examples [#15521](https://github.com/chef/chef/pull/15521) (Thanks, [@plechenko-coupa](https://github.com/plechenko-coupa)!)
* fix: ensure load_all_files ignores broken links in the cookbook dir [#15006](https://github.com/chef/chef/pull/15006)

## Compliance Phase
* Updated support for openssl and use Test-Kitchen locally for testing until Test-Kitchen Enterprise is ready [#15571](https://github.com/chef/chef/pull/15571), and [#15468](https://github.com/chef/chef/pull/15468)
* Fix handling of frozen_string_literals [#15363](https://github.com/chef/chef/pull/15363), and [#15580](https://github.com/chef/chef/pull/15580)
* fix compliance phase reporting when quiet mode is set to true [#14779](https://github.com/chef/chef/pull/14779)
* Updating cert pathing for hab [#15504](https://github.com/chef/chef/pull/15504)

## Other Things
* Only run docker TKE and -fips builds if a non-forked repo [#15487](https://github.com/chef/chef/pull/15487) (Thanks, [@stringsn88keys](https://github.com/stringsn88keys)!)
* Enforce description content for PRs [#15456](https://github.com/chef/chef/pull/15456)

## Resource updates
* Add comprehensive documentation for REST resource [#15461](https://github.com/chef/chef/pull/15461)
* remove uuidtools [#15351](https://github.com/chef/chef/pull/15351)
* Delete osx_profile resource. [#15184](https://github.com/chef/chef/pull/15184) (Thanks, [@williamtheaker](https://github.com/williamtheaker)!)
* json/yml recipes - [recipe#from_hash] Add include_recipes key [#15299](https://github.com/chef/chef/pull/15299) (Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)!)
* Dedupe membership when modifying group. [#14987](https://github.com/chef/chef/pull/14987) (Thanks, [@williamtheaker](https://github.com/williamtheaker)!)
* performance improvement - Add `any_children?` method when looking up cookbook dependencies [#15244](https://github.com/chef/chef/pull/15244) (Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)!)
* Updated the knife ec backup to preserve the frozen cookbook status [#15204](https://github.com/chef/chef/pull/15204) (Thanks, [@ashiqueps](https://github.com/ashiqueps)!)
* adds environment properties to apt_package, dnf_package and yum_package [#14868](https://github.com/chef/chef/pull/14868) (Thanks, [@kristofvandam](https://github.com/kristofvandam)!)
* performance improvement - searching for manifest records [#14829](https://github.com/chef/chef/pull/14829)

## Packages
* Catch accidental changes to the chef gems in Gemfile.lock [#15446](https://github.com/chef/chef/pull/15446). Occasionally chef gem specs in the Gemfile.lock get modified to be out of sync with the current version. This will flag PRs that have that problem. Can be appeased by manual-update in the PR description.
* Test recipes using test-kitchen-enterprise on docker containers [#15401](https://github.com/chef/chef/pull/15401)
* No longer supporting Intel-based Macs. Remove macos-15-intel due to corefoundation gem issue [#15352](https://github.com/chef/chef/pull/15352)
* Move build_query outside of with_helper block [#15059](https://github.com/chef/chef/pull/15059) (Thanks, [@dafyddcrosby](https://github.com/dafyddcrosby)!)
* Removing kernel 2 support [#14595](https://github.com/chef/chef/pull/14595)
* Reducing the list of esoteric platforms [#14586](https://github.com/chef/chef/pull/14586)
* don't ship specs [#15231](https://github.com/chef/chef/pull/15231)
* forward port of old chef-powershell dll removal change from #15190 [#15215](https://github.com/chef/chef/pull/15215)

## Dependency Updates
* Update chef-powershell gem to 18.6.6 [#15426](https://github.com/chef/chef/pull/15426)
* Updating chef-zero, and rest-client [#15419](https://github.com/chef/chef/pull/15419)

## Security
* This initial release of Chef-19 DOES NOT include FIPS support. We expect to have that ready in the immediate near future, however.
* Replace YAML.load_stream with regex for security [#15477](https://github.com/chef/chef/pull/15477) (Thanks, [@nikhil2611](https://github.com/nikhil2611)!)
* Bundle update --conservative rack to 3.2.4 [#15441](https://github.com/chef/chef/pull/15441)
* Updating uri to get past a CVE [#15138](https://github.com/chef/chef/pull/15138) 
* Chef::Util::Powershell::PSCredential leaks plaintext on .inspect [#14887](https://github.com/chef/chef/pull/14887) (Thanks, [@jaymzjulian](https://github.com/jaymzjulian)!)
* Updating webrick to overcome a CVE [#14698](https://github.com/chef/chef/pull/14698) 
* Port rdoc vulnerability update from chef 18 [#14648](https://github.com/chef/chef/pull/14648)
* Update for Rake [#14596](https://github.com/chef/chef/pull/14596)