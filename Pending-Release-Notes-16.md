## Compliance Phase Improvements

## New Resources

## Resource Updates

## System Detection

### Improved RHEL Derivative Detection

Ohai now detects XCP-ng 8, Rocky Linux, and Virtuozzo as being part of the `rhel` platform family. 

### Windows Package Detection

32bit applications on 64bit Windows hosts are now properly detected by Ohai in the `node['packages']` attribute. Thanks for this fix [@knightorc](https://github.com/knightorc)!

## Packaging

### Solaris 11.3 Support

Solaris 11.3 support is back due to popular demand. If you've upgraded to Solaris 11.4 Chef Infra Client will continue to work, but this way you'll have a bit longer to plan your upgrade.

## Security