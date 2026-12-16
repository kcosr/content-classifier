# Changelog

## [Unreleased]

### Added

- Select `provider.auth.kind = "bearer_environment"` to read a token from
  `CLASSIFIER_PROVIDER_TOKEN`. Existing `bearer_file` and `none` settings still
  work. Use a different proxy variable if you previously used this reserved
  name. See [authentication](docs/configuration.md#authentication) for the
  Content Redactor rollout and token limits.
  ([#1](https://github.com/kcosr/content-classifier/pull/1))
