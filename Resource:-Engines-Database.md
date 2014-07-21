# Rendering Engine Expansion

The rendering engines database is designed to reduce repetition within the [[User Agent files|Resource: User Agents Database]]. When running a build, the engine "expansion" takes place. Unlike the [[Platform Expansion|Resource: Platforms Database]] there is no replacement of any placeholders.

For example, if you had the following engines database:

```json
{
  "engines": {
    "Engine1": {
      "properties": {
        "RenderingEngine_Name": "WebKit",
        "RenderingEngine_Version": "unknown"
      }
    },
    "Engine2": {
      "inherits": "Engine1",
      "properties": {
        "RenderingEngine_Version": "2.0"
      }
    }
  }
}
```

You could then use the `Engine1` and `Engine2` identifiers in the `engine` definition in the UA JSON file:

```json
{
  "division": "Division",
  "sortIndex": 100,
  "userAgents": [
    {
      "userAgent": "UA",
      "engine": "Engine1",
      "properties": {
        "Parent": "DefaultProperties",
        "Comment": "UA",
        "Browser": "UA"
      },
      "children": {
        "match": "UA String (*)",
        "engine": "Engine2"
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
RenderingEngine_Name="WebKit",
RenderingEngine_Version="unknown"

[UA String (*Platform 1*)]
Parent=UA
RenderingEngine_Version="2.0"
```

Note that any properties in the engine definition are copied across into the child sections in the INI file (in the example, the `RenderingEngine_Version` field).

# Engine Definition

The definition for a engine should look like the following JSON object:

```
{
  /* Engine Identifier */: {
    "inherits": /* optional Parent Identifier */,
    "properties": {
      /* Properties for expansion */
    }
  }
}
```