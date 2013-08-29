I propose making source file formats in JSON. It's really easy, readable, parsable etc. which should make contribution easy.

**Update 2013-08-29: I have removed previous schema information as I've done away with it. I'm working on a new schema version, updates to go here soon :)**

# Prototype

A prototype of this new proposed system can be seen on my fork of the browscap repository, on the **new-json-format** branch.

https://github.com/asgrim/browscap

## Current Status of Prototype

I now have a working import/generation system on my prototype (as can be seen in the [README.md - "Demonstrating Functionality"](https://github.com/asgrim/browscap/blob/new-json-format/README.md#demonstrating-functionality)).

Although the new JSON schema is verbose and more or less is parallel with the INI schema, it brings us a step closer to generating the INI files ourselves. We can now look at how the source files can be simplified.