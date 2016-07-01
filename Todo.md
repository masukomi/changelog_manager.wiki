## Todo Items 

The following are in no particular order. Help in implementing any of them would be greatly appreciated.

1. Improve test suite
3. Hack STDIN to use `/dev/tty` so that we can use it as a git pre-commit hook.
4. Enable it to generate the Changelog entries for a specific version only. This is useful as content when generating annotated tags. 
  * The initial work for this is already in place. It mostly just needs to be exposed to users.
5. Enable support for tags
6. Internationalization of all text (probably via the [crystal-i18n shard](https://github.com/whity/crystal-i18n))
7. Addition of standard Keep a Changelog header section
  * allowing users to customize it with their own file
    (maybe in `~/.config/changelog_manager/header.md` ?) would be nice
8. Adding support for "Unreleased" section
  * Just add `HEAD` as the most recent "tag" and then do something to make sure it gets output as "Unreleased"


## Tag Support Details
Users should be able to 
* exclude entries with specific tag(s).
* display _only_ entries with specific tag(s).
* have tags included in the visual output
  * this will start us diverging from [KeepAChangelog.com](http://keepachangelog.com)