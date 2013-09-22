The user agents database is located in the **resources/user-agents** folder in the main repository. The folder is split up into sections depending on the type of user agent:

* **resources/user-agents/apps** - contains UAs for native mobile apps, embedded apps and so on
* **resources/user-agents/browsers** - contains UAs for normal browsers
* **resources/user-agents/core** - core data - default properties and default (fallback) browser
* **resources/user-agents/crawlers** - bots, crawlers, search engines etc.

The user agents are described in a JSON file format.

## Format

### Divisions

Each individual **.json** file is rendered in the INI file as a "division", which is a section headed like so:

```ini
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;; Division Name

[UserAgent/1.*]
Some=Property
Another=Value
```

The UA file for this would look like:

```json
{
  "division": "Division Name",
  "sortIndex": 1120,
  "userAgents": [
    {
      "userAgent": "UserAgent\/1.*",
      "properties": {
        "Some": "Property",
        "Another": "Value"
      }
    }
  ]
}
```

The sort index is a "global" sort index which allows overall ordering of the Browscap INI files. The `userAgents` property should contain an array of "User Agent objects" (see reference below).

#### Version interpolation

Version interpolation is a way of re-using the same User Agent definition for multiple versions that have the same match strings, just with different versions.

**TODO: Complete this documentation**

### User Agent objects

Each user agent object can be a very simple object consisting of a user agent match string (or simple identifier, which can be used as a tree identifier) and a set of properties:

```json
{
  "userAgent": "Foo\/1.* Bar\/10.*",
  "properties": {
    "Parent": "DefaultProperties",
    "Comment": "Foo Bar browser",
    "Version": "1.0",
    "MajorVer": "1",
    "MinorVer": "0",
    "Tables": "true"
  }
}
```

### Platform interpolation

This allows you to easily specify that a browser appears on many platforms easily. This is done by adding a `children` definition, with a match and `platforms` array, e.g.:

```json
{
  "userAgent": "FooBarBrowser",
  "properties": {
    "Parent": "DefaultProperties",
    "Comment": "Foo Bar browser",
    "Version": "1.0",
    "MajorVer": "1",
    "MinorVer": "0",
    "Tables": "true"
  },
  "children": {
    "match": "Foo\/1.* Bar\/10. (#PLATFORM#)*,
    "platforms": ["Win8_32", "Win8_64", "Android_4_1", "WinPhone8"]
  }
}
```

This user agent will now render *four* times, each with a different platform specification. Version interpolation can also be used in the `children.match` string.

## Schema Reference

### Division object reference

* **division**: Name of the division (output as an INI comment)
* **versions**: Enable version interpolation for the specified versions
* **sortIndex**: Global sort index
* **userAgents**: Array of user agents

### User Agent object reference

* **userAgent**: Identifier, or User Agent match
* **properties**: Array of properties
* **children**: Children object

### Children object reference

* **match**: User Agent match
* **platforms**: Enables platform interpolation for the specified platforms

### Properties reference

* **Parent**: Parent user agent
* **Comment**: A comment about the UA
* *more tbc*