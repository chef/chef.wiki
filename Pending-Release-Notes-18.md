## Compliance Phase Improvements

## New Resources

## Resource Updates
  * chef/chef:
    * fix bug in `chef_client_config` resource template for `client.rb` [chef/chef#14255](https://github.com/chef/chef/pull/14255) - [Stromweld](https://github.com/Stromweld)
fix bug in `client.rb` when listed property is a `bool` and checks for `.empty?` generate undefined method error.
    * Safeguard for undefined and fix reference to CHEF_FOUNDATION_VERSION [chef/chef#14252](https://github.com/chef/chef/pull/14252) - [tpowell-progress](https://github.com/tpowell-progress)
Change to `pre-command` is to prevent:

```
C:/bk018dc96f97171dc5b89d/.buildkite/hooks/pre-command: line 19: [: ==: unary operator expected
```

The change in `prep_and_run_tests.ps1` is to match `omnibus_chef_build.ps1` in using `${env:CHEF_FOUNDATION_VERSION}` instead of `$CHEF_FOUNDATION_VERSION`. The environment variable `CHEF_FOUNDATION_VERSION` gets forwarded via `--env CHEF_FOUNDATION_VERSION` in the `docker` invocation, but that will population the `$env:` variable inside the container.

    * add umask to chef_client_systemd_timer [chef/chef#14238](https://github.com/chef/chef/pull/14238) - [Stromweld](https://github.com/Stromweld)
Add property to modify the Service UMask directive in the SystemD unit content. This allows fixing of the chef-client umask for files and directories created by chef-client. Hardened systems change the system default which then breaks chef-client package installs and file creations for configuration management.

    * Fix requiring of chef-utils/version_string. [chef/chef#14256](https://github.com/chef/chef/pull/14256) - [tpowell-progress](https://github.com/tpowell-progress)
Fixes a problem that most recently manifested in a `bundle install` in `chef/cheffish` but we've since other manifestations elsewhere. The problem is that the `eval(IO.read("chef-utils/lib/chef-utils/version_string.rb"))` doesn't fix the fact that `chef-utils/version_string` isn't in the load path for the later `require "chef-utils/version_string"` another solution might be to just `eval` or `require "chef-utils/version_string"` but the `eval` feels like unnecessary messiness.

Example error:
```
[!] There was an error while loading `chef-universal-mingw-ucrt.gemspec`: cannot load such file -- chef-utils/version_string. Bundler cannot continue.

 #  from /home/runner/work/cheffish/cheffish/vendor/bundle/ruby/3.1.0/bundler/gems/chef-718b2ef032da/chef-universal-mingw-ucrt.gemspec:1
 #  -------------------------------------------
 >  gemspec = instance_eval(File.read(File.expand_path("chef.gemspec", __dir__)))
 #  
 #  -------------------------------------------
```


    * remove repetitive words [chef/chef#14281](https://github.com/chef/chef/pull/14281) - [carrychair](https://github.com/carrychair)

    * correct logic for `use_choco_list` in chocolatey_package provider [chef/chef#14227](https://github.com/chef/chef/pull/14227) - [jaymzjulian](https://github.com/jaymzjulian)
This fixes a regression that happened in a refactor, where the `use_choco_list` logic got flipped when changing how the global option worked.  Additionally, this fixes a bug that was introduced with multi-case package name compares not being downcased correctly.  The other half of the caching was the bigger win in my test environment, so i didn't catch the performance regression until I deployed the chef18 code more widely in our org.

Additionally, it didn't fail tests because the selection regression actually stopped the broken code from being hit at all.  This updates the tests to have the two mechanisms return different output, so the tests can tell that the correct one is being hit. 

    * Replace Chef trademark with distro name in deprecation warnings. [chef/chef#14279](https://github.com/chef/chef/pull/14279) - [williamtheaker](https://github.com/williamtheaker)

Deprecation warnings currently use a hardcoded product name, which could instead use the distro-specific product string.

```
Deprecation warnings that must be addressed before upgrading to Chef Infra 19:

  The resource in the cookbook should declare `unified_mode true` at 1 location:
    - /Users/foo/.cinc/local-mode-cache/cache/cookbooks/example/resources/test.rb:34:in `block in class_from_file'
   See https://docs.chef.io/deprecations_unified_mode/ for further details.
```

    * Updating the dev docs for releasing Chef [chef/chef#14285](https://github.com/chef/chef/pull/14285) - [johnmccrae](https://github.com/johnmccrae)
We needed to update the docs to take advantage of new processes.

    * fix kitchen-tests [chef/chef#14280](https://github.com/chef/chef/pull/14280) - [Stromweld](https://github.com/Stromweld)
This allows for easy testing with test-kitchen of latest version of chef-client in current channel

    * Cleaning up the installer [chef/chef#14298](https://github.com/chef/chef/pull/14298) - [johnmccrae](https://github.com/johnmccrae)
We have a bug against the hab installer here [Bug](https://chefio.atlassian.net/browse/CHEF-627). In a nutshell, the installer is calling a random bash executable. One problem is that we explicitly call bash from our script. Here we update the bash script (per comments from Marc Paradise in the bug) to remove the call to bash and let the hab_installer.sh figure it out. Then we set the downloaded script to mode 0755 so it's executable. That will be easier for customers to use and solve for which bash shell gets called. 

    * Removing OSX 10.15 support per request from Build Services [chef/chef#14291](https://github.com/chef/chef/pull/14291) - [johnmccrae](https://github.com/johnmccrae)
Removing OSX 10.15 support per request from Build Services

    * Add examples to snap_package resource. [chef/chef#14299](https://github.com/chef/chef/pull/14299) - [williamtheaker](https://github.com/williamtheaker)
The docs for `snap_package` don't make it clear that you need to specify classic confinement like so:


```ruby
snap_package 'hello' do
  options 'classic'
end
```

    * Fixed the issue with log level on the chef config [chef/chef#14294](https://github.com/chef/chef/pull/14294) - [ashiqueps](https://github.com/ashiqueps)
In the chef config, there are two different options to set the log level. One is the `log_level` and the other is the `verbose`. The verbose has more preference, meaning that if it is set, it will overwrite the log_level based on the verbosity level. 

Currently, If the verbosity is not set, the code will default the log_level to `warn` even if the user specifies a different log_level on the config.rb or the credentials file.

This PR will update that flow so that, if the verbosity is not set, it will use whatever value is already set on the log_level and if that is `:auto`(the default value), it will default to `warn`. 


    * [Immutablize#convert_value] reduce number of class comparisons [chef/chef#14234](https://github.com/chef/chef/pull/14234) - [dafyddcrosby](https://github.com/dafyddcrosby)
Noticed while doing #14226 (and orthogonal to it): on large amounts of Immutablize calls a decent amount of time is spent simply doing class comparisons for non-Hash/Array objects. We can reduce the comparisons by nearly half while retaining the prior optimization by checking for ImmutableArray/ImmutableMash *after* the object has already been identified as a Hash or an Array.

    * Sean simmons progress/chef 9252 [chef/chef#14310](https://github.com/chef/chef/pull/14310) - [sean-simmons-progress](https://github.com/sean-simmons-progress)
As we created new infrastructure, this file needed to be modified to work with the new queues. 

![image](https://github.com/chef/chef/assets/111799713/8393683c-3d8a-4247-92e1-d71f14be2942)


    * Added the databag_fallback attribute [chef/chef#14290](https://github.com/chef/chef/pull/14290) - [nikhil2611](https://github.com/nikhil2611)
When chef_vault_item was moved into chef client in #9477  the node attributes chef-vault and databag_fallback were never set. Any call to chef_vault_item in test kitchen will result in undefined method '[]' for nil:NilClass for node["chef-vault"]["databag_fallback"].

Setting this attribute to the node `node.default["chef-vault"]["databag_fallback"] = true`, this will fixed the undefined method '[]' for nil:NilClass for node["chef-vault"] and will also preserve the fall back to loading an unencrypted data bag item if the item we're trying to load isn't actually a vault item

    * moving back to supported release version of the plugin [chef/chef#14312](https://github.com/chef/chef/pull/14312) - [sean-simmons-progress](https://github.com/sean-simmons-progress)

    * Choco version check fails for Licensed Clients [chef/chef#14320](https://github.com/chef/chef/pull/14320) - [johnmccrae](https://github.com/johnmccrae)
Choco has 2 clients: Open Source and Licensed. The existing code worked great for open source customers. It fails for licensed customers. To be a 'licensed' customer you need the choco client, a license file and a package called the Chocolatey.Extension. Customers would attempt to use the chocolatey_package resource to install the extension but since the existing code used "choco --version" to get some details, the package would fail with a license warning. It's a chicken-egg issue. We need the package installed to make the warning go away and we can't get it installed unless we know which version of choco we're using. The workaround is the code below which queries the exe directly without actually invoking it. [Customer Bug](https://chefio.atlassian.net/browse/CHEF-9855)

Here is a comparison output from both methods:
```
❯ choco --version
2.2.2

❯ Get-ItemProperty "${env:ChocolateyInstall}/choco.exe" | select-object -expandproperty versioninfo| select-object -expandproperty productversion
2.2.2
```

    * [trivial] add missing markdown fence [chef/chef#14326](https://github.com/chef/chef/pull/14326) - [dafyddcrosby](https://github.com/dafyddcrosby)
    * Add note about adding account rights not taking immediate effect. [chef/chef#14325](https://github.com/chef/chef/pull/14325) - [tpowell-progress](https://github.com/tpowell-progress)
There is some confusion about `add_account_right` and whether it can take immediate effect in Windows in the same Chef run. Also updated the example for setting rights to use `windows_privilege_resource`

    * Chef 10065 - Support new IBM hosts [chef/chef#14321](https://github.com/chef/chef/pull/14321) - [poorndm](https://github.com/poorndm)
Bundle install on new IBM hosts were taking more time. Update the bundle install command to improve the build time.
update [omnibus-plugin](https://github.com/chef/omnibus-buildkite-plugin/compare/v0.2.86...v0.2.88) version to pick the new IBM hosts .
Since freebsd-12 EOL, updated the freebsd-13 as builder and deprecated the freebsd-12 support.

    * Disable merging of chocolatey searches [chef/chef#14327](https://github.com/chef/chef/pull/14327) - [jaymzjulian](https://github.com/jaymzjulian)
    * EC and modulo length update for OpenSSL 3 compatibility [chef/chef#14354](https://github.com/chef/chef/pull/14354) - [tpowell-progress](https://github.com/tpowell-progress)
Extracting fixes for EC syntax and modulo length that will generate errors in OpenSSL 3.0. Gem installs of chef on 3.1 (see: unit tests in GitHub Actions) are already flagging this due to the update of `macOS@latest` runners to use ARM which has OpenSSL 3 installed.

    * Remove EOL Warning [chef/chef#14366](https://github.com/chef/chef/pull/14366) - [Stromweld](https://github.com/Stromweld)
Since there is no specific timeline for major version releases this code is irrelevant now.

    * hyperv added to virtualization helper [chef/chef#14359](https://github.com/chef/chef/pull/14359) - [snohio](https://github.com/snohio)

hyperv was missing from the virtualization helpers. There is no host, only guest.

    * Revert "Add missing `description` to windows_service load_current_resource for idempotent check to be successful" [chef/chef#14334](https://github.com/chef/chef/pull/14334) - [tpowell-progress](https://github.com/tpowell-progress)
    * Test FIPS MD5 [chef/chef#14387](https://github.com/chef/chef/pull/14387) - [tpowell-progress](https://github.com/tpowell-progress)

Add a test to validate FIPS' invalidation of MD5 hashes from the OpenSSL library.

Integration on CentOS, RHEL, Ubuntu, and Windows should show the following in the [Chef OSS Verify Pipeline](https://buildkite.com/chef-oss/chef-chef-main-verify/) (FIPS enabled/linked)

```
chef-client fips
  Do not error enabling fips_mode if FIPS linked
  Error on MD5 if fips_mode
```

Debian and SLES integration tests should show the FIPS disabled results
```
chef-client fips
  Error enabling fips_mode if FIPS not linked
  Do not error on MD5 if not fips_mode
```


    * Move Ubuntu 18.04 kitchen test to Virtualbox + Vagrant  [chef/chef#14392](https://github.com/chef/chef/pull/14392) - [tpowell-progress](https://github.com/tpowell-progress)
Snap has been erroring for 18.04 in kitchen-test with the following error in API body that is being parsed:

`ERROR cannot reload udev rules: exit status 2\nudev output:` 

Moving to the vagrant + virtualbox section (`vm_lnx_x86_64`)

    * Sean simmons progress/chef 11286 freebsd13 fix [chef/chef#14401](https://github.com/chef/chef/pull/14401) - [sean-simmons-progress](https://github.com/sean-simmons-progress)

    * [Knife#pattern_arg_from] Use start_with? [chef/chef#14384](https://github.com/chef/chef/pull/14384) - [dafyddcrosby](https://github.com/dafyddcrosby)

    * update kitchen-tests platforms [chef/chef#14395](https://github.com/chef/chef/pull/14395) - [Stromweld](https://github.com/Stromweld)

Add ubuntu 24.04 to tests and fix macos-latest is now run on apple silicon vs x86 in github actions.

    * [CookbookManifest#files_for] Avoid unnecessary allocations [chef/chef#14388](https://github.com/chef/chef/pull/14388) - [dafyddcrosby](https://github.com/dafyddcrosby)

    * [StateTracking] Do in-place compact [chef/chef#14390](https://github.com/chef/chef/pull/14390) - [dafyddcrosby](https://github.com/dafyddcrosby)
`compact` creates a new Array object, which is unnecessary here. Use `compact!` instead

    * [CookbookSynchronizer#ensure_cookbook_paths] Move file_cache_path method out of loop [chef/chef#14391](https://github.com/chef/chef/pull/14391) - [dafyddcrosby](https://github.com/dafyddcrosby)
We don't expect the file cache path to change midway through the loop, so don't call the method for it O(cookbook) times.

    * [PathHelper#join] Reduce allocations [chef/chef#14385](https://github.com/chef/chef/pull/14385) - [dafyddcrosby](https://github.com/dafyddcrosby)

    * Revert "zypper_package: Fix idempotency issue" [chef/chef#14408](https://github.com/chef/chef/pull/14408) - [johnmccrae](https://github.com/johnmccrae)
    * update latest license_scout version [chef/chef#14413](https://github.com/chef/chef/pull/14413) - [muthuja](https://github.com/muthuja)
pick the latest version of license_scout to fix the errors on main builds https://buildkite.com/chef/chef-chef-main-validate-adhoc/builds/1534#018fdcb9-31d2-4fa4-a730-6bd0a0f6a08b/223-1355

    * [Immutablize#convert_value] return already frozen String objects [chef/chef#14226](https://github.com/chef/chef/pull/14226) - [dafyddcrosby](https://github.com/dafyddcrosby)
One of the reasons DeepMergeCache flaps are so bad for performance is that we `dup` new objects that aren't Hashes/Arrays during the creation of the cache, but we also freeze the new objects well. Freezing an Object makes further modification of the object result in RuntimeError, which means they are already immutable.

Given the expectation that the objects aren't able to be further modified, creating duplicate objects (which are then also frozen) appears to be needless, since we can instead pass the frozen object during ImmutableMash/ImmutableArray creation.

This *significantly* cuts the number of `Kernel#dup` calls in a run.

References:
- https://docs.ruby-lang.org/en/master/Object.html#method-i-freeze
- https://docs.chef.io/release_notes_client/#13.0.113-freezing-immutable-merged-attributes

    * [CookbookVersionLoader#load_all_files] Do directory test after name check [chef/chef#14349](https://github.com/chef/chef/pull/14349) - [dafyddcrosby](https://github.com/dafyddcrosby)
    * conservative update of vault [chef/chef#14423](https://github.com/chef/chef/pull/14423) - [tpowell-progress](https://github.com/tpowell-progress)
    * Remove extra asterisk [chef/chef#14429](https://github.com/chef/chef/pull/14429) - [IanMadd](https://github.com/IanMadd)

Remove an extra asterisk from the chef_gem resource examples.

This asterisk shows up in the [examples for this resource](https://docs.chef.io/resources/chef_gem/#examples) and someone asked what it was relating to.

    * [Chefignore#parse_ignore_file] Use strip! on lines [chef/chef#14348](https://github.com/chef/chef/pull/14348) - [dafyddcrosby](https://github.com/dafyddcrosby)
    * Move attribute merge NIL checks into inject  [chef/chef#14218](https://github.com/chef/chef/pull/14218) - [dafyddcrosby](https://github.com/dafyddcrosby)

Saw this while doing some profiling of attributes reads/writes. By moving the `merge_with == NIL` conditional out of the `deep_merge!` and `hash_only_merge!` methods, there's less method overhead over the course of a run since attribute keys generally aren't set on every attribute type (ie default/force_default/normal/override/force_override/automatic).

    * Comment property of sysctl resource does not define system state [chef/chef#14309](https://github.com/chef/chef/pull/14309) - [drdev](https://github.com/drdev)

    * pick the latest version of license_scout which will fix infra-client … [chef/chef#14446](https://github.com/chef/chef/pull/14446) - [muthuja](https://github.com/muthuja)
pick the latest version of license_scout which will fix infra-client build errors since the main url was changed 

    * Updating Chef Foundation [chef/chef#14449](https://github.com/chef/chef/pull/14449) - [johnmccrae](https://github.com/johnmccrae)
Updating Chef-Foundation to pull in updates from Omnibus-Software that fix this issue: [Ruby Patches](https://github.com/chef/omnibus-software/pull/1914) : WIndows throwing encoding (utf-8) errors when retrieving data from the registry.

    * Adds AllowClobber powershell_package resource [chef/chef#14382](https://github.com/chef/chef/pull/14382) - [mikef-nl](https://github.com/mikef-nl)
Cuurently powershell_package does not allow for the usage of the -AllowClobber switch

    * [FileCache#Find] N to 1 calls for file matching [chef/chef#14351](https://github.com/chef/chef/pull/14351) - [dafyddcrosby](https://github.com/dafyddcrosby)
This moves pre-computable values from the inner loop of `#find` to outside of the loop.

    * [ChefConfig] Add memoization to var_root_dir and var_chef_dir methods [chef/chef#14368](https://github.com/chef/chef/pull/14368) - [dafyddcrosby](https://github.com/dafyddcrosby)

These two methods get hit with each call to [cache_path](https://github.com/dafyddcrosby/chef/blob/f52a96dafa46968fd5ca21db35b83f649acb387f/chef-config/lib/chef-config/config.rb#L374-L375), and are essentially constant values.


## Packaging
* Amazon and Ubuntu now support FIPS for ARM.

## Security
* OpenSSL 3.0.9 has been introduced for all platforms except macOS, Windows, and AIX
