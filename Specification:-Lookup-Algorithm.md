# Introduction

This page describes how to look up the browser for a specific user agent using the data. Optimisations and implementation specifics are not a part of this specification though may be appended as advice.

# Specification Status

Version: Pre Version Draft

Versioning not determined.

This specification has not been fully verified against current implementations.

# Algorithm

Took look up a browser by user agent requires a list of one or more [patterns](https://github.com/browscap/browscap/wiki/Specification:-Patterns).

The user agent should be tested against all patterns to produce a list of matching patterns.

By convention, the list contains a match all pattern as a fallback so there should always be at least one match.

If there is a single matching pattern then that should be used to identify the browser.

If there are multiple matching patterns the longest pattern should be used to identify the browser.

If there are multiple patterns of the longest length then the pattern that is earliest in the list of patterns should be used to identify the browser.

The method of determining the length of a pattern is described in the pattern specification.