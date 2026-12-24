# CLAUDE.md

- `bundle exec rake` runs the specs and RuboCop.
- `bundle exec rake release` tags the version and pushes the gem to RubyGems.
- The `inherited` hook propagates `@bitwise_attributes` and `@bitwise_aliases` to subclasses via `dup`, so STI subclasses pick up parent definitions and can add their own.
