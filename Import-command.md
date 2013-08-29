The "import" command is designed to allow importing of the `full_asp_browscap.ini` file into the proposed JSON schema (see: [[Proposal: JSON Source File Schema]]).

In the prototype, I am using [this file](https://gist.github.com/asgrim/6371434) to develop.

For example:

```bash
$ bin/browscap import build/chrome26.ini 
Written 1 user agents to JSON: defaultproperties.json
Written 27 user agents to JSON: chrome-26-0.json
$
```
