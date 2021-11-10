## Compliance Phase Improvements

### CLI Output

Chef Infra Client will now always show the Compliance Phase output on the CLI when run.

## New Resources

## Resource Updates

### All Resources

The umask common property has been updated to accept both Strings and Integers, restoring pre-Chef Infra Client 17 behavior on several resources.

### chef_client_launchd

The `chef_client_launchd` resource has been updated to properly handle restarting the Chef Infra Client service when a configuration change is made.

### rhsm_register

The `rhsm_register` resource has been updated with new properties for managing how a node is registered with RHSM:
- server_url
- base_url
- service_level
- release

See the [rhsm_register resource documentation](https://docs.chef.io/resources/rhsm_register/) for more information on using these new properties.

## Packaging

## Security

