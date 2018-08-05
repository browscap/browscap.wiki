# Rendering Browser Expansion

The browser database is designed to reduce repetition within the [[User Agent files|Resource: User Agents Database]]. When running a build, the browser "expansion" takes place. Unlike the [[Platform Expansion|Resource: Platforms Database]] there is no replacement of any placeholders.

For example, if you had the following browser database:

```json
{
  "1password": {
    "type": "application",
    "properties": {
      "Browser": "1Password",
      "Browser_Maker": "AgileBits, Inc."
    },
    "lite": false,
    "standard": true
  },
  "1passwordthumbs": {
    "type": "application",
    "properties": {
      "Browser": "1PasswordThumbs",
      "Browser_Maker": "AgileBits, Inc."
    },
    "lite": false,
    "standard": true
  }
}
```

You could then use the `1password` and `1passwordthumbs` identifiers in the `browser` definition in the UA JSON file:

```json
{
  "division": "Division",
  "sortIndex": 100,
  "userAgents": [
    {
      "userAgent": "UA",
      "browser": "1password",
      "properties": {
        "Parent": "DefaultProperties",
        "Comment": "UA"
      },
      "children": {
        "match": "UA String (*)",
        "browser": "1passwordthumbs"
      }
    }
  ]
}
```

In the generated INI file, this would generate 2 sections:

```ini
[UA]
Parent=DefaultProperties
Comment=UA
Browser="1Password"
Browser_Maker="AgileBits, Inc."

[UA String (*Platform 1*)]
Parent=UA
Browser="1PasswordThumbs"
```

Note that any properties in the browser definition are copied across into the child sections in the INI file.

# Browser Definition

The definition for a engine should look like the following JSON object:

```
{
  /* Browser Identifier */: {
    "type": /* browser type */,
    "properties": {
      /* Properties for expansion */
    }
  }
}
```

# Browser Property Definition

For browser information we have the following properties.

## Browser
This is the Name of the browser.

## Browser_Maker
The Company/Organisation which created or maintained the browser.