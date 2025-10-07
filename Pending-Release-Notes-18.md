## Compliance Phase Improvements

## New Resources

## Resource Updates
* Facebook gave us an update to increase performance on building arrays of cookbooks [#15274](https://github.com/chef/chef/pull/15274). 
* We had a bug in the chocolatey install resource that bypassed the custom url option and downloaded the installer from Choco always. We correct that here. [#15306](https://github.com/chef/chef/pull/15306)
* Updated the knife ec backup to preserve the frozen cookbook status [#15217](https://github.com/chef/chef/pull/15217)
* Backport of apt_repository patches #15209, #15218, #15220 [#15235](https://github.com/chef/chef/pull/15235)
* Correcting an issue with nils causing havoc on the ohai plug-in path[#15229](https://github.com/chef/chef/pull/15229)
* Updating knife to correct the chef dependency version [#15211](https://github.com/chef/chef/pull/15211)

## Packaging
* NOTE: For this release only, we will not have a package for AIX. 
* We added an SBOM (software bill of materials) to the builds now. [#15317](https://github.com/chef/chef/pull/15317)
* We updated the Github runners to match recent updates to Chef Workstation. [#15313](https://github.com/chef/chef/pull/15313)
* We had to add a new ubuntu fips tester [#15290](https://github.com/chef/chef/pull/15290)
* Remove specs from final builds [#15232](https://github.com/chef/chef/pull/15232)
* Removed chef-powershell-shim files from the build as they are coming directly from the gem [#15190](https://github.com/chef/chef/pull/15190)
* Adding Blackduck workflows for chef-18 [#15093](https://github.com/chef/chef/pull/15093)
* Updating Workflows so the SBOM works correctly [#15319](https://github.com/chef/chef/pull/15319)
* 5 PR's that updated the copyright notice and changed attribution from "Author:" to "Contributed by:". The last PR in the series is [#15326](https://github.com/chef/chef/pull/15326)

## Security
* Update certs [#15223](https://github.com/chef/chef/pull/15223)
* Updated the activesupport dependency for CVE-2023-22796 [#15298](https://github.com/chef/chef/pull/15298)
