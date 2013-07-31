I propose making source file formats in JSON. It's really easy, readable, parsable etc. which should make contribution easy.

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
 |         |    |    |-- chrome-28.json
 |         |    |    |-- chrome-27.json
 |         |    |    |-- chrome-26.json
 |         |    |    +-- chrome-25.json (...)
 |         |    +-- google-bots
 |         |         |-- google-image-bot.json
 |         |         +-- google-bot.json
 |         |-- microsoft
 |         |    |-- ie
 |         |    |    |-- ie10.json
 |         |    |    +-- ie9.json (...)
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
      "maker": "Apple"
    },
    {
      "deviceId": 2,
      "name": "iPad",
      "maker": "Apple"
    },
    {
      "deviceId": 3,
      "name": "PC",
      "maker": "Various"
    },
    {
      "deviceId": 3,
      "name": "Playstation",
      "maker": "Sony"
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
      "maker": ""
    },
    {
      "platformId": 3,
      "name": "Win7",
      "maker": "Windows 7"
    },
    {
      "platformId": 4,
      "name": "Win8",
      "maker": "Windows 8"
    },
    ...
  ]
}
```

## rendering-engines.json


```json
{
  "comment": "Registry of rendering engines",
  "platforms": [
    {
      "renderingEngineId": 1,
      "name": "Trident",
      "description": "For Internet Explorer since version 4.0 and embedded WebBrowser controls (such as Internet Explorer shells, Maxthon and some media players)."
    },
    {
      "renderingEngineId": 2,
      "name": "WebKit",
      "maker": "For Google Chrome, iOS (including both mobile Safari, WebViews within third-party apps, and web clips), Safari, Arora, Midori, OmniWeb, Shiira, iCab since version 4, Web, SRWare Iron, Rekonq, and in Maxthon 3."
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
  "name": "Chrome 27.0",
  "parent": "Default Properties",
  "properties": {
    "frames": true,
    "iframes": true,
    "javascript": true,
    ...
  },
  "children": [
    {
      "match": "Mozilla/5.0 (*Linux i686*) AppleWebKit/* (KHTML, like Gecko)*Chrome/27.*Safari/*",
      "properties": {
        "platformId": 2,
      }
    },
    {
      "match": "Mozilla/5.0 (*Windows NT 6.1*) AppleWebKit/* (KHTML, like Gecko)*Chrome/27.*Safari/*",
      "properties": {
        "platformId": 3,
      }
    },
    {
      "match": "Mozilla/5.0 (*Windows NT 6.2*) AppleWebKit/* (KHTML, like Gecko)*Chrome/27.*Safari/*",
      "properties": {
        "platformId": 8,
      }
    }
    
  ]
}
```

# Processing

* `$ bin/browscap build`
** Parse supplementary .json (devices/platforms/rendering engines)
** Grep `user-agents` directory for all files
*** Each UA can inherit from a "parent" (which will refer to the "name" field of the parent)
*** All UAs would therefore need to be loaded before we can create the tree
**** Use gathered data to generate "the files" in format specified in [[RFC-GeneratedFileFormats]]