All changelog entries are stored in `JSON` files. Alternate tools for creating changelog entries can be created. You just need to adhere to the following specification:

Example Changelog Entry
```
{
	"type"        : "Added",
	"ticket"      : "5",
	"url"         : "https://github.com/masukomi/changelog_manager/issues/5",
	"description" : "Added support for Unreleased section",
	"tags"        : []
}
```

All fields are required

### type

Valid options:

* Added
* Changed
* Fixed
* Deprecated
* Removed
* Security
* Unspecified

### ticket

Valid options:

* null
* any string representing a unique id in your ticketing system

### url

Valid options:

* null
* any valid URL

### description

Must be a string describing the change. 
Must not include trailing newlines.
Newline characters in the string are discouraged, but if present 

### tags
The value must be an array and it must contain strings, or nothing.