# Platform Expansion

The platforms database is designed to reduce repetition within the [[User Agent files|Resource: User Agents Database]]. When running a build, the platform "expansion" takes place, and replaces the `#PLATFORM#` token in UA matches with the interpolated platform match from the designated platform list.

For example, if you had the following platforms database:

```json
{
  "platforms": {
    "Platform1": {
      "match": "*Platform 1*",
      "properties": {
        "Platform": "Platform 1",
        "Win32": "true"
      }
    },
    "Platform2": {
      "match": "*Platform 2*",
      "properties": {
        "Platform": "Platform 2",
        "Win32": "false",
        "Win64": "true"
      }
    }
  }
}
```

You could then use the `Platform1` and `Platform2` identifiers in the `platforms` definition in the UA JSON file:

```json
{
  "division": "Division",
  "sortIndex": 100,
  "userAgents": [
    {
      "userAgent": "UA",
      "properties": {
        "Parent": "DefaultProperties",
        "Comment": "UA",
        "Browser": "UA"
      },
      "children": {
        "match": "UA String (#PLATFORM#)",
        "platforms": ["Platform1", "Platform2"]
      }
    }
  ]
}
```

In the generated INI file, this would generate 3 sections:

```ini
[UA]
Parent=DefaultProperties
Comment=UA
Browser=UA

[UA String (*Platform 1*)]
Parent=UA
Platform=Platform 1
Win32=true

[UA String (*Platform 2*)]
Parent=UA
Platform=Platform 2
Win32=false
Win64=true
```

Note that any properties in the platform definition are copied across into the child sections in the INI file (in the example, the `Platform`, `Win32` and `Win64` fields).

# Platform Defintion

The definition for a platform should look like the following JSON object:

```
{
  /* Platform Identifier */: {
    "match": /* Match string */,
    "inherites": /* optional Parent Identifier */,
    "properties": {
      /* Properties for expansion */
    }
  }
}
```