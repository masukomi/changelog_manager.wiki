## [1.2.2] - 2017-06-10
### Fixed
*  src compiled but compiling changelogs was broken

## [1.2.1] - 2017-06-10
### Added
* [\[7\]](https://github.com/masukomi/changelog_manager/issues/7) Added --with-tags=TAGS option enabling primary tag use-case

### Fixed
*  Updated syntax to compile with Crystal 0.22.0

## [1.2.0] - 2016-08-03
### Added
* [\[13\]](https://github.com/masukomi/changelog_manager/issues/13) Added support for optional personal_config.json file allowing for personal config that differs from the project's
*  Added utils/description_by_file tool for admins

### Fixed
* [\[12\]](https://github.com/masukomi/changelog_manager/issues/12) Automatically adds config.json when created / upgraded

## [1.1.0] - 2016-07-29
### Added
*  new entry creation now honors git_add setting in config file
*  Added ChangelogConfig#write_to(path : String)
*  ChangelogConfig now has git_add boolean option

### Changed
*  Upgraded config.json with git_add set to true
*  Updated README with complitation improvement for macOS
*  ChangelogDatabase now auto-writes / upgrades config file

## [1.0.0] - 2016-07-28
### Added
*  Added support for -h / --help command line args
* [\[8\]](https://github.com/masukomi/changelog_manager/issues/8) Now derives ticket urls from the provided ID if possible.

### Changed
*  Switched flag for generating changelog from -l/--last to -c/--compile
*  Changelog entries now encase ticken number in square brackets
*  Changelog entry json files now have nillable ticket and url

## [0.9.0] - 2016-07-03
### Added
*  Added CONTRIBUTING.md to help folks know how to contribute.
* [\[5\]](https://github.com/masukomi/changelog_manager/issues/5) Added support for Unreleased section
*  Added support for remaining Keep A Changelog change types

### Changed
*  Improved readme, added link to download the latest pre-compiled version

### Fixed
* [\[1\]](https://github.com/masukomi/changelog_manager/issues/1) Edits to past entries in past tags won't be repeated any more.

## [0.8.0] - 2016-06-29
### Added
*  Added just enough of _everything_ to get it working.