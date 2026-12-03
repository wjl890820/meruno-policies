# meruno-policies

Versioned, immutable notice and policy pages for the Meruno app.

- Each published version lives in its own directory, for example `privacy/staging-test/stg-YYYY-MM-DD-v1/index.html`.
- A published file is never edited or removed. Any change is published as a new version in a new directory.
- Apps bind consent to the exact bytes of a version (SHA-256), so editing a published file would invalidate that binding.
