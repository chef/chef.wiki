## Compliance Phase Improvements
- Update Inspec and Train in the Gemfile.lock. [#15042](https://github.com/chef/chef/pull/15042)

## New Resources
- We added support for recipes in JSON format. [#15106](https://github.com/chef/chef/pull/15106)

## Resource Updates
- We're moving to Ruby 3.1.7 for Chef-18. This PR verifies that version and ensures that there are no pending CVE's. [#15144](https://github.com/chef/chef/pull/15144)
- Chef-18 previously was not handling Ohai custom plug-ins correctly. The plug name would cause an Attribute Not Found error. Correcting CHEF-11588 - busted custom ohai plugins [#15115](https://github.com/chef/chef/pull/15115)
- Chef-18 removed support for the activesupport ".present?" method. [#15108](https://github.com/chef/chef/pull/15108)
- Chef-18 added environment properties to apt_package, dnf_package and yum_package. [#15091](https://github.com/chef/chef/pull/15091)
- We fixed a bug with the apt_repository resource where it was erroneously accepting empty keys. [#15043](https://github.com/chef/chef/pull/15043)
- Chef-18 was using a splunkforwarder test in Habitat. The source package for it in builder had to be updated to the 'chef' origin. This PR updates Chef-18 to reflect the package name changes. [#15099](https://github.com/chef/chef/pull/15099)
- [#15097](https://github.com/chef/chef/pull/15097) Corrects the error - "NameError: uninitialized constant Net::Protocol" during chef-zero external tests
- We corrected a bug in the 'irb' prompt that caused the cursor to jump. [#15069](https://github.com/chef/chef/pull/15069)
- We fixed an idempotency issue with a de-armoring bug in the apt_repository resource. [#15056](https://github.com/chef/chef/pull/15056) 

## Packaging
- We dropped support for Windows Server 2019 in the Github workflows and added support for Windows Server 2025. [#15096](https://github.com/chef/chef/pull/15096)
- We added support for Ubuntu 24.04 x86-64 and Arm64 platforms. [#15062](https://github.com/chef/chef/pull/15062)
- Testing on Rocky 9 was being funky. We corrected that by forcing a refresh of the dnf cache and metadata. [#15072](https://github.com/chef/chef/pull/15072)
- Disable pre-build tasks for OpenSSL. [#15063](https://github.com/chef/chef/pull/15063)
- Correct a bug when loading openssl on Windows during testing. [#15040](https://github.com/chef/chef/pull/15040)
- Update chef-foundation to 3.2.23 [#15054](https://github.com/chef/chef/pull/15054)
- Remove Resource Reporter testing on Windows. The test was broken and causing overwhelming output. [#15034](https://github.com/chef/chef/pull/15034)
- We updated the testers to pull Chef-Foundation builds from the Stable channel, rather than the Current channel. [#15032](https://github.com/chef/chef/pull/15032)
- We updated the builders as well to pull Chef-Foundation builds from the Stable channel, rather than the Current channel. [#15023](https://github.com/chef/chef/pull/15023)
- Chocolatey spec testing was failing due to an odd error with the date gem. Here we install an older version temporarily to overcome that. [#15005](https://github.com/chef/chef/pull/15005)

## Security
- Chef-18 now supports the OpenSSL Ruby Gem version 3.3.0. [#15147](https://github.com/chef/chef/pull/15147)
- We updated our URI dependency to 1.0.3. [#15131](https://github.com/chef/chef/pull/15131)
- Chef-Zero was updated to pull in dependency changes to overcome CVEs. [#15117](https://github.com/chef/chef/pull/15117)

The following CVE's are being listed here because they are being explicitly addressed in this release or because a customer/community member asked about a specific CVE and we are confirming that Chef Infra is no longer impacted by it. 
Corrected in this release:
<html>
<body>
<!--StartFragment--><div class="tableView-content-wrap" data-prosemirror-initial-todom-render="true" data-prosemirror-content-type="node" data-prosemirror-node-name="table" data-prosemirror-node-block="true" data-pm-slice="1 1 []"><div data-testid="table-alignment-container" style="display: flex;justify-content: center"><div class="pm-table-resizer-container" style="width: min(calc(100cqw - 104px), 1800px);"><div class="resizer-item display-handle" style="--ak-editor-table-gutter-padding: 104px; --ak-editor-table-max-width: 1800px; --ak-editor-table-min-width: 49px; box-sizing: border-box; max-width: min(calc(100cqw - var(--ak-editor-table-gutter-padding)), var(--ak-editor-table-max-width)); min-width: var(--ak-editor-table-min-width); position: relative; user-select: auto; width: min(calc(100cqw - var(--ak-editor-table-gutter-padding)), 1800px);"><span class="resizer-hover-zone"><div class="pm-table-container" data-number-column="false" data-layout="center" data-testid="table-container"><div class="pm-table-sticky-sentinel-top" data-testid="sticky-sentinel-top"></div><div class="pm-table-row-controls-wrapper"><div></div></div><div class="pm-table-with-left-shadow" style="visibility: hidden"></div><div class="pm-table-wrapper">
CVE-2024-49761
--
https://nvd.nist.gov/vuln/detail/cve-2022-24999
https://nvd.nist.gov/vuln/detail/cve-2025-46727
CVE-2023-5363
https://nvd.nist.gov/vuln/detail/cve-2023-6237
https://nvd.nist.gov/vuln/detail/cve-2022-23308https://nvd.nist.gov/vuln/detail/cve-2025-32414 https://nvd.nist.gov/vuln/detail/cve-2025-32415
https://nvd.nist.gov/vuln/detail/cve-2022-30123
https://nvd.nist.gov/vuln/detail/cve-2024-27281
https://nvd.nist.gov/vuln/detail/cve-2024-5535
https://nvd.nist.gov/vuln/detail/cve-2024-7264
https://nvd.nist.gov/vuln/detail/cve-2023-3446
https://nvd.nist.gov/vuln/detail/cve-2023-3817
https://nvd.nist.gov/vuln/detail/cve-2023-5363
https://nvd.nist.gov/vuln/detail/cve-2023-6237
https://nvd.nist.gov/vuln/detail/cve-2024-25126
https://nvd.nist.gov/vuln/detail/cve-2024-26141
https://nvd.nist.gov/vuln/detail/cve-2024-26146
https://nvd.nist.gov/vuln/detail/cve-2024-7264

</div><div class="pm-table-with-right-shadow" style="visibility: hidden"></div><div class="pm-table-sticky-sentinel-bottom" data-testid="sticky-sentinel-bottom"></div></div></span></div></div></div></div><!--EndFragment-->
</body>
</html>[CVE-2024-49761](https://nvd.nist.gov/vuln/detail/CVE-2024-49761)

https://nvd.nist.gov/vuln/detail/cve-2022-24999 

https://nvd.nist.gov/vuln/detail/cve-2025-46727 

[CVE-2023-5363 ](https://nvd.nist.gov/vuln/detail/cve-2023-5363)

https://nvd.nist.gov/vuln/detail/cve-2023-6237 

https://nvd.nist.gov/vuln/detail/cve-2022-23308

https://nvd.nist.gov/vuln/detail/cve-2025-32414 

https://nvd.nist.gov/vuln/detail/cve-2025-32415  

https://nvd.nist.gov/vuln/detail/cve-2022-30123 

https://nvd.nist.gov/vuln/detail/cve-2024-27281 

https://nvd.nist.gov/vuln/detail/cve-2024-5535 

https://nvd.nist.gov/vuln/detail/cve-2024-7264 

https://nvd.nist.gov/vuln/detail/cve-2023-3446 

https://nvd.nist.gov/vuln/detail/cve-2023-3817 

https://nvd.nist.gov/vuln/detail/cve-2023-5363 

https://nvd.nist.gov/vuln/detail/cve-2023-6237 

https://nvd.nist.gov/vuln/detail/cve-2024-25126 

https://nvd.nist.gov/vuln/detail/cve-2024-26141 

https://nvd.nist.gov/vuln/detail/cve-2024-26146 

https://nvd.nist.gov/vuln/detail/cve-2024-7264

Corrected in a previous release:
CVE-2019-0657 - affects .net framework up to 4.7.2., .net core 2 - we are on 4.8.1, core 8.0
CVE-2019-0980 - affects .net framework up to 4.8, .net core 2 - we are on 4.8.1, core 8.0
CVE-2019-0981 - same as 0657
CVE-2020-8130 - applies to OpenSUSE and Ruby 2.5. Chef 18 is bound to Ruby 3.1.7
CVE-2021-24112 - applies to .net core up 6.x - we are on .net core 8
CVE-2023-22796 - affects activesupport 7.0.0 - to 7.0.4.1 - We are on version 7.0.8.7
CVE-2023-28120 - cross-site scripting bug in activesupport affects 7.0.4 - We are on version 7.0.8.7
CVE-2023-38037 - affects activesupport 7.0.7.1 - We are on version 7.0.8.7