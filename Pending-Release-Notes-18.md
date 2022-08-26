## Compliance Phase Improvements


## New Resources

### REST Resource

Added with [PR #12755](https://github.com/chef/chef/pull/12755)

This creates a resource partial that can be used in a custom resource like this:


```ruby
  use "core::rest_resource"

  provides :rest_resource_by_query, target_mode: true

  property :address, String, required: true
  property :prefix, Integer, required: true
  property :gateway, String

  rest_api_collection "/api/v1/addresses"
  rest_api_document   "/api/v1/address/?ip={address}"
  rest_property_map({
    address: "address",
    prefix: "prefix",
    gateway: "gateway",
  })

```

This adds REST operations to the Resources DSL using target mode via the [train-rest](https://github.com/tecracer-chef/train-rest) gem.

This also extends the use partial declaration to pull `core::` partials out of `lib/chef/resource/core_partials` which could be extended in the future for any similar kinds of differently-flavored resources while still keeping them custom resources and allowing use from within the custom resource DSL without using inheritance.
## Resource Updates


## Packaging


## Security

