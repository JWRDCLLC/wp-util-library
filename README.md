# wp-util-library

A WordPress utility library with logging and a custom post type builder.

| Field  | Value |
|--------|-------|
| Type   | library |
| Client | internal |
| Status | active |
| Stack  | PHP 7.4+, WordPress, Composer (`jwrdcllc/wp-util-library`) |

## Setup

Install with Composer: `composer require jwrdcllc/wp-util-library`.

## Test

none

## Deploy / release

none documented. The library is consumed through Composer.

## Configuration

none

## Usage

- `WPUtils\Logger::info()` and `WPUtils\Logger::error()` write to Simple History's `SimpleLogger()` if it's installed, and fall back to `error_log`.
- `WPUtils\SimpleCPTBuilder::build($single_label, $plural_label, $supported_features)` registers a custom post type. The default features are title, editor, thumbnail, excerpt, custom fields, and author.

## Links

- Repository: git@github.com:JWRDCLLC/wp-util-library.git
- Live / staging site: none
- Tickets or docs: `CHANGELOG.md`
