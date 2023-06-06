## Compliance Phase Improvements

## New Resources

## Resource Updates

## Packaging

## Security

* `chef-powershell` updated to use C++'s `wcscpy_s` instead of `wcscpy` to better protect memory boundaries and prevent buffer overruns. Also resolves `FFI::Yajl` errors for certain Windows use cases (1 vCPU) [(](https://github.com/chef/chef/commit/2c9911d11b09fff09b753f736d878bc03c61de55)https://github.com/chef/chef/pull/13762[)](https://github.com/chef/chef/commit/2c9911d11b09fff09b753f736d878bc03c61de55)
