I propose making source file formats in JSON. It's really easy, readable, parsable etc. which should make contribution easy.

**Update 2013-08-28: This proposed schema _may not work_. On further investigation and development on my prototype the INI files have a lot more intricacies than I thought there was initially. This is definitely not a straightforward job, so the information below should be used with caution.**

# Prototype

A prototype of this new proposed system can be seen on my fork of the browscap repository, on the **new-json-format** branch.

https://github.com/asgrim/browscap

## Current Status of Prototype

Working on the [[Import Command]] to import a basic browscap.ini - I am using [this INI](https://gist.github.com/asgrim/6371434) to test initially.

Both the `ImportCommand` and the `BrowscapIniGenerator` classes need a lot of work at the moment.

To test, I do this:

```bash
$ bin/browscap -v import build/chrome26.ini
$ bin/browscap build
$ bin/browscap diff build/browscap.ini build/chrome26.ini
```

The idea of course is to make the code work so that the output `browscap.ini` matches the source `chrome26.ini`. Once this works with my test INI,  the next steps would be something like:

* Work on a more complete browscap.ini - more UAs and stuff
* Repeat in increasingly larger stages until the `full_asp_browscap.ini` can be imported into the JSON schema, and exported, producing the same contents in the INI file
* Write code to output the various different formats (e.g. lite, php, standard etc.) - check they all match
* Testing can be done with current live files (i.e. `bin/browscap import full_asp_browscap.ini`) and comparing against the variations
* At this point, we are more or less ready to "go live" with the new generator
* After that, we can examine the source files and see if we can perform any simplifications (for example instead of having a file for each version of Chrome, just have one file with a #VERSION# tag as described below)

# Important Notice

This proposal is for the format of the **SOURCE** files, **NOT** the "generated" files that are used by libraries such as *browscap.dll* and PHP's *get_browscap()* method. The generated files are, at present, going to remain exactly the same format to maintain backwards compatibility.

The intention of changing the **SOURCE** files is to make it easier for everyone to contribute (by way of pull requests) to the future of the project. If the format below is well documented and clear, it will make it easy for anyone to contribute to the project.

# Folder Structure

This tree shows a proposed folder structure.

The folder structure within `user-agents` is entirely arbitrary, and just allows for easy location of UA definitions. Any `.json` file within the `user-agents` folder is in the **"user-agent.json"** format specified below.

The `default-properties.json` contains a list of default properties (in the same format as any other UA.json) that are inherited by all other UAs.

```
browscap
 |-- src
 |    +-- (...)
 |-- resources
 |    |-- devices.json
 |    |-- platforms.json
 |    |-- rendering-engines.json
 |    +-- user-agents
 |         |-- google
 |         |    |-- chrome
 |         |    |    |-- chrome-a.json
 |         |    |    |-- chrome-b.json (...)
 |         |    +-- google-bots
 |         |         |-- google-image-bot.json
 |         |         +-- google-bot.json
 |         |-- microsoft
 |         |    |-- ie
 |         |    |    |-- ie-a.json
 |         |    |    +-- ie-b.json (...)
 |         |    +-- bing-bot
 |         |         +-- bing-bot.json
 |         |-- misc.json
 |         +-- default-properties.json
 +-- bin
      +-- browscap
```

## devices.json

```json
{
  "comment": "Registry of devices",
  "devices": [
    {
      "deviceId": 1,
      "name": "iPhone",
      "maker": "Apple",
      "match": "iPhone *"
    },
    {
      "deviceId": 2,
      "name": "iPad",
      "maker": "Apple",
      "match": "iPad *"
    },
    {
      "deviceId": 3,
      "name": "PC",
      "maker": "Various"
    },
    {
      "deviceId": 3,
      "name": "Playstation",
      "maker": "Sony",
      "match": "Playstation"
    },
    ...
  ]
}
```

## platforms.json

```json
{
  "comment": "Registry of platforms",
  "platforms": [
    {
      "platformId": 1,
      "name": "BeOS",
      "description": ""
    },
    {
      "platformId": 2,
      "name": "Linux",
      "maker": "",
      "match": "*Linux i686*"
    },
    {
      "platformId": 3,
      "name": "Win7",
      "maker": "Windows 7",
      "match": "Windows 7*"
    },
    {
      "platformId": 4,
      "name": "Win8",
      "maker": "Windows 8",
      "match": "Windows 8*",
    },
    ...
  ]
}
```

## rendering-engines.json


```json
{
  "comment": "Registry of rendering engines",
  "renderingEngines": [
    {
      "renderingEngineId": 1,
      "name": "Trident",
      "description": "For Internet Explorer since version 4.0 and embedded WebBrowser controls (such as Internet Explorer shells, Maxthon and some media players)."
    },
    {
      "renderingEngineId": 2,
      "name": "WebKit",
      "maker": "For Google Chrome, iOS (including both mobile Safari, WebViews within third-party apps, and web clips), Safari, Arora, Midori, OmniWeb, Shiira, iCab since version 4, Web, SRWare Iron, Rekonq, and in Maxthon 3.",
      "matches": "AppleWebKit/*",
    },
    ...
  ]
}
```

## user-agent.json

```json
{
  "name": "Default Properties",
  "properties": {
    "frames": false,
    "iframes": false,
    "javascript": false,
    ...
  }
}
```

```json
{
  "name": "Chrome",
  "parent": "Default Properties",
  "match": "Mozilla/5.0 (#PLATFORM#) #RENDERER# (KHTML, like Gecko)*Chrome/#VERSION# Safari/*",
  "versions": ["24.*", "25.*", "26.*", "27.*"],
  "renderingEngines": [2],
  "platforms": [2,3,4],
  "devices": [3],
  "properties": {
    "frames": true,
    "iframes": true,
    "javascript": true,
    ...
  }
}
```

# User Agent File Format Description

In the source files, the match strings give a little flexibility, but because of the restrictions that we must generate backwards-compatible strings in the INI files ("the files"), we still cannot use such dynamic match methods such as [PCRE](http://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions). The following descriptions about each type of match:

* `#PLATFORM#` must have a corresponding `platforms` property that indicates the available matches. An individual match will be generated in the INI files for each platform. The platform IDs must match those defined in `platforms.json`.
* `#VERSION#` must have corresponding `versions` property that indicates available versions. An individual *GROUP* of matches will be generated for each version (so a match for Chrome 28.0 for example, and then a platform for each version of Chrome 28.0)
* `#DEVICE#` if specified, dynamic device matching will be performed. If the UA pertains only to a single device (e.g. "PC") then you may specify a single `device`
* `#RENDERER#` must have corresponding `renderingEngines` property. Usually only one would apply to each UA, but it is done in the same way as the other matches for consistency and potential future expansion
* `*` - should be interpreted the same as the Regular Expression `.*`
* `?` - should be interpreted the same as the Regular Expression `.`

All the `#SOMETHING#` matches work in the same way. They match something in the `match` property, and have corresponding foreign matches - i.e. they refer to other files, and they should be an array of "foreign keys" (if you understand [RDBMS](http://en.wikipedia.org/wiki/Relational_database_management_system), it is intended to work the same way). The only exception is `#VERSION#` which should be specified within the JSON array.

# Processing

* `$ bin/browscap build`
* Parse supplementary .json (devices/platforms/rendering engines)
* Grep `user-agents` directory for all files
* Each UA can inherit from a "parent" (which will refer to the "name" field of the parent)
* All UAs would therefore need to be loaded before we can create the tree
* Use gathered data to generate "the files" in format specified in [[RFC-GeneratedFileFormats]]