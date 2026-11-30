# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

### Changed

- Make the plugin compatible with the Content Security Policy

## [1.6.1] - 2026-11-05

### Added

- Add Transifex translations link to README

### Fixed

- Fix `Serialization of 'Closure' is not allowed` error when authorizing a new mailbox from the mail collector form
- Fix issue with dropdown AJAX URL on subdirectory installations causing login field to disappear in the mail collector form

## [1.6.0] - 2026-10-06

### Added

- GLPI 12 compatibility
- Sudo mode

### Fixed

- Fix mail collector login field not synced with the selected OAuth authorization on form load
- CI: fix Psalm cache directory, drop the stray `glpi-project/tools` composer dependency, declare a unique composer autoloader suffix

## [1.5.4] - 2026-08-04

### Fixed

- Show the specific OAuth authorization error instead of a generic message
- Ignore the connection host/port/security level entered on the authorization diagnostic form and always use the provider's own values
- Escape mail collector host and login when displayed on the application's "Mail collectors" tab

## [1.5.3] - 2026-06-24

### Fixed

- Improve rendering

## [1.5.2] - 2026-06-24

### Fixed

- Improve authorization checks

## [1.5.1] - 2026-05-12

### Fixed

- Hide the client secret field by rendering it as a password input

## [1.5.0] - 2025-09-29

## Fixed
- Fix missing icon and fix escape HTML special chars

## [1.5.0] - 2025-09-29

### Added

- GLPI 11 compatibility

## [1.4.4] - 2025-09-19

## Fix

- Fix UI for the copy to clipboard button
- Remove useless params for proxy configuration
