## Compliance Phase Improvements
- Upgrade InSpec 5.22.40 from InSpec 5.22.36
  - Remove dependency on `active-support` method `.blank?`
  - Streaming report fix to capture progress correctly (inspec#6936, inspec#6912 backport)

## knife
- Updating Train support to allow for more connection types: `winrm` and `ssh` plus certain `train` plugins not in the deny list. (chef#14208)

## Packaging
- switched to `proxifier2` gem to reflect changes in `ruby/uri`
- finished removing support for Ruby 2.7. No further testing against that version. (chef#14260)

